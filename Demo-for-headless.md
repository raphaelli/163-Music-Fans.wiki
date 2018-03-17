```python
chrome_options = webdriver.ChromeOptions()
# 使用headless无界面浏览器模式
chrome_options.add_argument('--headless')
chrome_options.add_argument('--disable-gpu')
chrome_options.add_argument("--window-size=1280,800")
chrome_options.binary_location ="H:\Program Files (x86)\Chrome\Application\chrome.exe"
# 声明浏览器
a = webdriver.Chrome(chrome_options=chrome_options)
```