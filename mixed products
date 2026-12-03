import os
import io
import re
import pandas as pd
import requests
from bs4 import BeautifulSoup
from concurrent.futures import ThreadPoolExecutor

# 1. Fetch DCS Feed
feed_url = os.environ.get("DCS_FEED_URL")
if not feed_url:
    feed_url = "https://dcs.dk/pricelist?kundenummer=Shymon%20Uzzman&type=145501b95430d58794cf995b683fd7eef9a976"

response = requests.get(feed_url, timeout=30)
response.raise_for_status()

# 2. Load CSV Data (keep EAN nummer as string so leading zeros are preserved)
df = pd.read_csv(
    io.StringIO(response.text),
    sep=';',
    quotechar='"',
    dtype={'EAN nummer': str},
)
df.columns = df.columns.str.strip()

# Clean up EAN column values for exact matching
df['EAN_Clean'] = (
    df['EAN nummer']
    .astype(str)
    .str.strip()
    .str.replace(r'\.0$', '', regex=True)
    .str.zfill(13)
)

# 3. Target EAN Whitelist (63 Unique EANs)
TARGET_EANS = [
    "0815158012979", "0815158012955", "0815158013242", "8151580164506", "0815158013426",
    "4015588611568", "0074590544725", "4008496942060", "4008496590087", "4008496790913",
    "4008496873340", "4008496652822", "4008496759323", "4008496653027", "4008496938322",
    "4008496794751", "5038061138290", "4008496938353", "5038061100631", "4008496975716",
    "8710103961987", "7319599031498", "8710103291381", "4054278777689", "4002516769781",
    "4242002830414", "7319599031467", "7319599031443", "3165140713603", "3023372025706",
    "4242005076581", "3023372025744", "4002516769606", "4008496781027", "4008496871964",
    "5410585428659", "5099206066908", "5099206077447", "5099206039414", "0840244604516",
    "0193575008554", "8806095039763", "0195950667363", "0840244600334", "8806095660981",
    "6921815625766", "6921815626626", "6921815626770", "0725882060446", "8591680183845",
    "6974434222717", "6942103189692", "6942103168185", "0195951378923", "0195951263854",
    "0195949689567", "0195949133695", "0195951263496", "0194253715122", "0194252542330",
    "0195949655968", "0190198737878", "0195949776175"
]

TARGET_EANS_CLEAN = [ean.strip().zfill(13) for ean in TARGET_EANS]

# Filter catalog strictly by Whitelist
df_whitelist = df[df['EAN_Clean'].isin(TARGET_EANS_CLEAN)].copy()

# 4. Filter Stock & Availability (Minimum 5 stock)
df_whitelist['Stock'] = pd.to_numeric(df_whitelist['Beholdning'], errors='coerce').fillna(0)
df_whitelist = df_whitelist[df_whitelist['Stock'] >= 5]
df_whitelist = df_whitelist[df_whitelist['Lagerstatus [Ja Lager eller leveringstiden for varen]'].astype(str).str.lower().str.contains('ja|yes', na=False)]

# 5. Parse Price column
price_col = next((col for col in df_whitelist.columns if 'pris' in col.lower() or 'price' in col.lower()), 'Pris')
df_whitelist['Parsed_Price'] = pd.to_numeric(df_whitelist[price_col].astype(str).str.replace(',', '.', regex=False), errors='coerce').fillna(0)

df_whitelist['EAN nummer'] = df_whitelist['EAN_Clean']
df_final = df_whitelist.drop(columns=['EAN_Clean']).copy()

# 6. Authenticated Scraper Session
session = requests.Session()
session.get("https://dcs.dk/", headers={'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64)'}, timeout=15)

debug_logs = []

def get_images(row):
    product_link = row.get('Produkt link', '')
    item_name = row.get('Varenavn', 'Unknown')
    images = []

    if isinstance(product_link, str) and product_link.startswith('http'):
        try:
            headers = {
                'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36',
                'Referer': 'https://dcs.dk/',
            }
            res = session.get(product_link, headers=headers, timeout=10)
            debug_logs.append(f"Item: {item_name} | Status: {res.status_code} | Link: {product_link}")

            if res.status_code == 200:
                soup = BeautifulSoup(res.text, 'html.parser')

                # Scan script elements
                scripts = soup.find_all('script')
                for script in scripts:
                    if script.string and '/upload/products/' in script.string:
                        found = re.findall(r'\/upload\/products\/[a-zA-Z0-9_\/.-]+\.(?:jpg|jpeg|png)', script.string)
                        for f in found:
                            full_url = f.startswith('http') and f or f"https://dcs.dk{f if f.startswith('/') else '/' + f}"
                            cleaned = full_url.replace('/cache/product_list_grid/', '/').replace('/cache/product_view_main/', '/')
                            if cleaned not in images:
                                images.append(cleaned)

                # Fallback to img tags
                if not images:
                    img_tags = soup.find_all('img', src=lambda s: s and '/upload/products/' in s)
                    for img in img_tags:
                        src = img.get('src', '')
                        if 'brand' in src.lower() or 'logo' in src.lower():
                            continue
                        full_url = src if src.startswith('http') else f"https://dcs.dk{src}"
                        cleaned = full_url.replace('/cache/product_list_grid/', '/').replace('/cache/product_view_main/', '/')
                        if cleaned not in images:
                            images.append(cleaned)
        except Exception as e:
            debug_logs.append(f"Error scraping {product_link}: {str(e)}")

    return images

print("Extracting images...")
rows = df_final.to_dict('records')
with ThreadPoolExecutor(max_workers=5) as executor:
    all_images = list(executor.map(get_images, rows))

# Write debug log to file so we can inspect it in GitHub
with open('scraper_debug.txt', 'w', encoding='utf-8') as f:
    f.write("\n".join(debug_logs))

# Assign extracted images across 16 separate image columns (NO broken flat fallback)
for i in range(16):
    col_name = f'Image_URL_{i+1}'
    df_final[col_name] = [imgs[i] if len(imgs) > i else '' for imgs in all_images]

# 7. Save Output File
output_filename = 'dcs_batch_products.csv'
df_final.to_csv(output_filename, sep=';', index=False)
print(f"Sync finished successfully. {output_filename} updated with {len(df_final)} items.")
