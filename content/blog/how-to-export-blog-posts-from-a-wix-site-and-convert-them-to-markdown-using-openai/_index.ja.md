---
title: "OpenAIでWixブログ記事をMarkdownにエクスポート"
date: 2025-06-24
description: "Python、Selenium、OpenAIを使用してWixブログのエクスポートを自動化。動的コンテンツの抽出、画像のダウンロード、HTMLからHugoやJekyll用のクリーンなMarkdownへの変換。"
keywords: ["Wixブログエクスポート", "HTMLをmarkdownに変換", "OpenAI markdown変換", "wixからmarkdown", "SEOブログ移行", "wixからhugo移行", "beautifulsoupスクレイパー", "selenium HTMLレンダリング", "OpenAI API自動化", "wixから静的サイトに移行", "wixブログスクレイパーpython"]
tags: ["wix", "markdown", "ブログ移行", "openai", "スクレイピング", "beautifulsoup", "selenium", "自動化", "SEO", "チュートリアル"]
cascade:
  type: docs
authors:
  - name: "Artem Meleshko"
    link: "https://www.linkedin.com/in/artem-meleshko/"
    image: "/images/about/artem-meleshko-founder-everappz.webp"
---

{{< ls-author-byline >}}

## なぜWixからブログ記事をエクスポートするのか？

**要約：** このガイドでは、3つのPythonスクリプトを使用してWixのブログ記事をMarkdownにエクスポートする方法を説明します。セットアップ用のランナー、Seleniumベースのスクレイパー、OpenAIを利用したHTMLからMarkdownへのコンバーターです。その結果、Hugo、Jekyll、その他の静的サイトジェネレーターですぐに使える、クリーンで移植性の高いMarkdownファイルが得られます。

WixにはブログをMarkdownにエクスポートする標準機能がありません。HugoやJekyllのような静的サイトジェネレーターに移行する場合は、レンダリングされたページをスクレイピングし、コンテンツを抽出して変換する必要があります。このチュートリアルでは、**Python、Selenium、BeautifulSoup**と**OpenAIのGPT API**を使って、この処理全体を自動化します。

パイプラインでは3つのスクリプトを使用します：

- `fetch_blog_posts.sh` — 環境をセットアップし、パイプラインを実行します
- `parse_blog_sitemap.py` — Seleniumでページをレンダリングし、コンテンツを抽出して画像をダウンロードします
- `generate_md.py` — OpenAIを使ってHTMLをMarkdownに変換します

## ステップ1：環境のセットアップ

Pythonの確認、仮想環境のセットアップ、依存関係のインストール、パイプラインの実行を行う`fetch_blog_posts.sh`を作成します。

```bash
#!/bin/bash

# setup_blog_scraper.sh
# Usage: bash setup_blog_scraper.sh

echo "🔍 Checking Python installation..."
if ! command -v python3 &> /dev/null; then
    echo "❌ Python 3 is not installed. Please install Python 3 and try again."
    exit 1
fi

echo "✅ Python 3 found: $(python3 --version)"

VENV_DIR=".venv"
if [ ! -d "$VENV_DIR" ]; then
    echo "📁 Creating virtual environment in $VENV_DIR..."
    python3 -m venv "$VENV_DIR"
else
    echo "✅ Virtual environment already exists."
fi

echo "⚙️ Activating virtual environment..."
source "$VENV_DIR/bin/activate"

echo "📦 Installing dependencies..."
pip install --upgrade pip
pip install beautifulsoup4 lxml selenium webdriver-manager

echo "🚀 Running blog sitemap parser..."
python3 parse_blog_sitemap.py

deactivate
```

## ステップ2：ブログコンテンツのスクレイピングと抽出

`parse_blog_sitemap.py`が主な処理を担当します：

1. サイトマップXMLを取得して、すべてのブログ記事のURLを見つけます
2. 各ページを**Selenium**でレンダリングします（Wixのコンテンツは動的に読み込まれるため必要です）
3. `<div id="content-wrapper">`を抽出して、記事のコンテンツだけを取り出します
4. すべての画像をローカルにダウンロードし、`src`属性を更新します
5. クリーンアップしたHTMLを`_index.html`として保存します
6. Markdownコンバーターを呼び出します

**なぜrequestsではなくSeleniumを使うのでしょうか？** WixはJavaScriptでコンテンツをレンダリングします。単純なHTTPリクエストでは中身のない空のページが返されます。SeleniumはヘッドレスのChromeブラウザを実行して、完全にレンダリングされたHTMLを取得します。

```python
#!/usr/bin/env python3
import os
import re
import time
import xml.etree.ElementTree as ET
from urllib.parse import urlparse
from bs4 import BeautifulSoup
import urllib.request
from selenium import webdriver
from selenium.webdriver.chrome.options import Options
from selenium.webdriver.chrome.service import Service as ChromeService
from webdriver_manager.chrome import ChromeDriverManager

# === CONFIG ===
SITEMAP_URL = "https://www.everappz.com/blog-posts-sitemap.xml"
BASE_OUTPUT_DIR = "downloads"
GPT_CONVERTER_SCRIPT = "generate_md.py"

# === UTILITIES ===

def fetch_rendered_html(url):
    options = Options()
    options.add_argument("--headless")
    options.add_argument("--disable-gpu")
    options.add_argument("--no-sandbox")
    options.add_argument("--disable-dev-shm-usage")
    options.add_argument("--window-size=1920,1080")
    driver = webdriver.Chrome(service=ChromeService(ChromeDriverManager().install()), options=options)
    try:
        driver.get(url)
        time.sleep(3)
        return driver.page_source
    finally:
        driver.quit()

def sanitize_filename(filename):
    return re.sub(r'[<>:"/\\\\|?*]', '_', filename)

def get_last_path_components(url, levels=2):
    parts = urlparse(url).path.strip("/").split("/")
    return os.path.join(*parts[-levels:])

def download_image(img_url, dest_folder):
    try:
        parsed = urlparse(img_url)
        filename = os.path.basename(parsed.path)
        dest_path = os.path.join(dest_folder, filename)
        print(f"📥 Downloading image: {img_url}")
        urllib.request.urlretrieve(img_url, dest_path)
        return filename
    except Exception as e:
        print(f"⚠️ Failed to download image: {img_url} - {e}")
        return None

def extract_content_wrapper(html):
    soup = BeautifulSoup(html, "html.parser")
    wrapper = soup.find("div", id="content-wrapper")
    return str(wrapper) if wrapper else ""

def update_image_sources(content_html, folder):
    from urllib.parse import urlparse
    soup = BeautifulSoup(content_html, "html.parser")

    for img in soup.find_all("img"):
        src = img.get("data-pin-media") or img.get("src")
        if src:
            try:
                parsed = urlparse(src)
                filename = os.path.basename(parsed.path)
                dest_path = os.path.join(folder, filename)
                print(f"📥 Downloading image: {src}")
                urllib.request.urlretrieve(src, dest_path)
                img["src"] = filename  # Update src to local path
            except Exception as e:
                print(f"⚠️ Failed to download image: {src} - {e}")
    return str(soup)
    
def parse_sitemap_and_process():
    os.makedirs(BASE_OUTPUT_DIR, exist_ok=True)
    sitemap_xml = urllib.request.urlopen(SITEMAP_URL).read()
    root = ET.fromstring(sitemap_xml)

    url_elems = root.findall("{http://www.sitemaps.org/schemas/sitemap/0.9}url")
    print(f"🔎 Total URLs found: {len(url_elems)}")

    for url_elem in url_elems:
        loc_elem = url_elem.find("{http://www.sitemaps.org/schemas/sitemap/0.9}loc")
        if loc_elem is not None:
            page_url = loc_elem.text.strip()
            print(f"\n🔗 Processing: {page_url}")
            try:
                subpath = get_last_path_components(page_url)
                folder_path = os.path.join(BASE_OUTPUT_DIR, subpath)
                os.makedirs(folder_path, exist_ok=True)

                html = fetch_rendered_html(page_url)
                wrapper_html = extract_content_wrapper(html)

                if not wrapper_html:
                    print(f"❌ No <div id='content-wrapper'> found in {page_url}")
                    continue

                updated_html = update_image_sources(wrapper_html, folder_path)

                index_html_path = os.path.join(folder_path, "_index.html")
                with open(index_html_path, "w", encoding="utf-8") as f:
                    f.write(updated_html)
                print(f"✅ Saved: {index_html_path}")

                # Optional: call markdown converter
                os.system(f"python3 {GPT_CONVERTER_SCRIPT} \"{index_html_path}\"")

            except Exception as e:
                print(f"❌ Failed to process {page_url}: {e}")

if __name__ == "__main__":
    parse_sitemap_and_process()
```

## ステップ3：OpenAIでHTMLをMarkdownに変換する

`generate_md.py`は各`_index.html`ファイルを読み込み、コンテンツをOpenAIのChat APIに送信して、得られたMarkdownを書き出します。

```python
#!/usr/bin/env python3
import os
import sys
import json
import time
import random
import urllib.request
import urllib.error
from bs4 import BeautifulSoup

# === CONFIGURATION ===
API_MODEL = "gpt-4o"
API_KEY_FILE = "OPENAI_API_KEY.TXT"
DISABLE_API_REQUESTS = False

def read_openai_api_key():
    with open(API_KEY_FILE, "r", encoding="utf-8") as f:
        return f.read().strip()

def call_openai_to_convert_to_markdown(html_content, api_key=None):
    if DISABLE_API_REQUESTS:
        return html_content

    if api_key is None:
        api_key = read_openai_api_key()

    time.sleep(round(random.uniform(1.0, 2.0), 2))

    system_prompt = (
        "You are a tool that converts HTML content from blog posts into well-structured Markdown (.md) format. "
        "Convert all visible text content and replace all <img> tags with Markdown image syntax using their local filenames. "
        "Retain the content hierarchy using proper markdown headers, and preserve paragraph structure. "
        "Make sure image alt attributes (if any) are preserved as the alt text in the markdown image syntax."
    )

    data = {
        "model": API_MODEL,
        "temperature": 0.3,
        "messages": [
            {"role": "system", "content": system_prompt},
            {"role": "user", "content": html_content}
        ]
    }

    request = urllib.request.Request(
        "https://api.openai.com/v1/chat/completions",
        data=json.dumps(data).encode("utf-8"),
        headers={
            "Authorization": f"Bearer {api_key}",
            "Content-Type": "application/json"
        }
    )

    try:
        with urllib.request.urlopen(request) as response:
            result = json.load(response)
            markdown = result["choices"][0]["message"]["content"].strip()
            return markdown
    except Exception as e:
        print(f"❌ OpenAI API request failed: {e}")
        return ""

def extract_html_content(file_path):
    with open(file_path, "r", encoding="utf-8") as f:
        html = f.read()
    soup = BeautifulSoup(html, "html.parser")
    return soup.prettify()

def write_markdown_file(output_path, markdown_text):
    with open(output_path, "w", encoding="utf-8") as f:
        f.write(markdown_text)
    print(f"✅ Markdown saved to {output_path}")

def main():
    if len(sys.argv) != 2:
        print("Usage: python3 generate_md.py path/to/_index.html")
        return

    html_file = sys.argv[1]
    if not os.path.exists(html_file):
        print(f"❌ File not found: {html_file}")
        return

    print(f"🔍 Converting HTML to Markdown: {html_file}")
    html_content = extract_html_content(html_file)
    markdown = call_openai_to_convert_to_markdown(html_content)
    if markdown:
        md_path = os.path.join(os.path.dirname(html_file), "_index.md")
        write_markdown_file(md_path, markdown)

if __name__ == "__main__":
    main()

```

## 出力フォルダーの構造

パイプラインを実行すると、ブログ記事ごとに専用のフォルダーが作成されます：

```
downloads/
  your-post-title/
    _index.html      # 抽出・クリーンアップ済みのHTML
    _index.md         # 変換済みのMarkdown
    image1.png        # ダウンロードした画像
    image2.png
```

## OpenAI APIキーの設定

APIキーを、スクリプトと同じディレクトリにある`OPENAI_API_KEY.TXT`というファイルに保存します：

```text
sk-XXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
```

## パイプライン全体の実行

```bash
bash fetch_blog_posts.sh
```

このコマンドひとつで、環境のセットアップ、サイトマップからのすべてのブログ記事のスクレイピング、画像のダウンロード、すべてのMarkdownへの変換が行われます。

## プロジェクトへの貢献

このプロジェクトはオープンソースです。バグ報告、機能の提案、プルリクエストを歓迎します。

{{< cards cols="1" >}}
  {{< ls-card link="https://github.com/everappz/wix-blog-export" title="GitHubのプロジェクト" icon="github" tag="open source" >}}
{{< /cards >}}

---

## よくある質問

{{% ls-details title="Wixブログ記事のスクレイピングに`requests`を使えないのはなぜですか？" closed="true" %}}
WixはJavaScriptで動的にコンテンツをレンダリングします。標準的なHTTPリクエストでは中身のない空のページが返されます。Seleniumはヘッドレスブラウザを実行して、完全にレンダリングされたHTMLを取得します。
{{% /ls-details %}}

{{% ls-details title="どのWixブログでも動作しますか？" closed="true" %}}
はい。スクレイパーはブログのサイトマップXMLを読み取り、各URLを処理します。`parse_blog_sitemap.py`の`SITEMAP_URL`変数を、ご自身のサイトのサイトマップを指すように変更するだけです。
{{% /ls-details %}}

{{% ls-details title="どのOpenAIモデルを使用していますか？" closed="true" %}}
スクリプトはデフォルトでGPT-4oを使用します。`generate_md.py`の`API_MODEL`変数を変更すると、別のモデルを使用できます。
{{% /ls-details %}}

{{% ls-details title="WixからHugoへの移行に使えますか？" closed="true" %}}
はい。出力はローカルの画像パスを含む標準的なMarkdownなので、Hugo、Jekyll、Astroなどの静的サイトジェネレーターでそのまま使えます。生成された`_index.md`ファイルにフロントマターを追加すれば、移行は完了です。
{{% /ls-details %}}

{{% ls-details title="OpenAI APIの費用はいくらですか？" closed="true" %}}
費用はブログ記事の数と長さによって異なります。中程度の長さの記事が50件ある一般的なブログで、GPT-4oのAPI使用料は数ドル程度です。
{{% /ls-details %}}

{{% ls-details title="このツールはオープンソースですか？" closed="true" %}}
はい。完全なソースコードは、オープンソースライセンスのもとで[GitHub](https://github.com/everappz/wix-blog-export)から入手できます。
{{% /ls-details %}}
