# Lemot-bug-wa-work
Lemot wa
# WhatsApp Message Spammer - via WhatsApp Web Automation
# Butuh: QR scan dulu, berfungsi real

from selenium import webdriver
import time

driver = webdriver.Chrome()
driver.get("https://web.whatsapp.com")
# Scan QR manual

def spam_message(contact_name, message, count=100):
    search_box = driver.find_element_by_xpath('//div[@contenteditable="true"][@data-tab="3"]')
    search_box.send_keys(contact_name)
    time.sleep(2)
    search_box.click()
    
    input_box = driver.find_element_by_xpath('//div[@contenteditable="true"][@data-tab="10"]')
    for i in range(count):
        input_box.send_keys(message)
        input_box.send_keys(u'\uE007')  # Enter key
        time.sleep(0.1)
    
    print(f"[+] Spammed {count} messages to {contact_name}")

# Jalanin
spam_message("Nama Kontak Target", "PESAN SPAM", 500)
