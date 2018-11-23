
from selenium import webdriver
import time

import json
import pickle
from selenium.webdriver.common.by import By
# WebDriverWait는 Selenium 2.4.0 이후 부터 사용 가능합니다.
from selenium.webdriver.support.ui import WebDriverWait
# expected_conditions는 Selenium 2.26.0 이후 부터 사용 가능합니다.
from selenium.webdriver.support import expected_conditions as EC


import os
import random
from PIL import Image
from PIL import ImageDraw
from PIL import ImageFont
from pytesseract import image_to_string
from tempfile import NamedTemporaryFile


#os.chdir(str(os.getcwd()) + '/capcha')
PWD = os.getcwd()
SEP = os.path.sep
FONT_FILE = SEP.join([PWD, "veramono.ttf"])
FONT_SIZE = 35
POOL = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ1234567890'

LENGTH = 6
WIDTH = 135
HEIGHT = 50

R = 215
G = 224
B = 227

options = webdriver.ChromeOptions()
options.add_argument('headless')

options.add_argument("disable-gpu")
options.add_argument("user-agent=Mozilla/5.0 (Windows NT 6.1; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/70.0.3538.102 Safari/537.36")


driver = webdriver.Chrome(chrome_options=options)
driver.implicitly_wait(3)

def generate_captcha(path):
	'''Parameters:
        PATH - path to where captha image will be stored
    Description:
        using PIL, generate captcha image and its value and return them.
        generated captha image is not encrypted,
        this module simply generate a image for the random character value
        if you want to encrypting captcha library,
        you should find other library like python-recaptcha or something.
    '''

	img = Image.open("./capcha/page" + path +".png")
	#area = (location['y'], location['x'],size['width'],size['height'])
	#area = (location['x'],location['y'],location['x']+size['width'],location['y']+size['height'])
	area = (39,337,192,378)
	img = img.convert('RGB')

	cropped_img = img.crop(area)
	
	#draw.text((5, 1), value, font=font, fill=col)
	#im = im.rotate(15, expand =1)
	
	cropped_img.save('./captcha_test/crop_page' + path+'.jpg')

def driver_get():
	driver.get("https://www.interpark.com/member/login.do?_method=initial&GNBLogin=Y&&wid1=wgnb&wid2=wel_login&wid3=login&imfsUserPath=http%3A%2F%2Fwww.interpark.com%2Fmalls%2Findex.html%3FgateTp%3D1&historyGoCnt=-1")
	driver.implicitly_wait(3)
	driver.switch_to.frame('subIframe')

	#element = driver.find_element_by_name('CaptchaFrame')
	#location = element.location
	#size = element.size
	for j in range(0,500):
		driver.save_screenshot("./capcha/page" + str(j) +".png")
	#generate_captcha(location, size,str(i))
		generate_captcha(str(j))
		sleep_time = random.randrange(0,5)
		time.sleep(sleep_time)
		print (sleep_time)
		driver.find_element_by_xpath('//div[@class="refresh"]/button').click()
		

if __name__ == '__main__':
	#for i in range(0,500):
	driver_get()
	time.sleep(1)
	driver.close()


------------------------------------------------------------------------------------------------------------------
Driver 사용 Crawl 기초

driver.get("https://secure-kr.uniqlo.com/member/showLogin.lecs?tracking=header_login&lpsYn=Y&returnUrl=https%3A%2F%2Fstore-kr.uniqlo.com%2Fdisplay%2FdisplayShop.lecs%3FstoreNo%3D83%26siteNo%3D50706%26displayNo%3DNQ1A13A07%26displayMallNo%3DNQ1%26FROM%3Dwww%26stonType%3DP%26FROM%3Dwww")
time.sleep(3)

driver.find_element_by_name('loginId').send_keys('dhdwotjd@gmail.com')
driver.find_element_by_name('password').send_keys('mooni%4818')

loginButton = driver.find_element_by_xpath('//div[@class="btn_area"]/a')

driver.execute_script("arguments[0].click();", loginButton)

#driver.find_element_by_xpath('//div[@class="btn_area"]/a').click()
time.sleep(5)

driver.get('https://secure-kr.uniqlo.com/mypage/mypage.lecs?tracking=header_mypage')
time.sleep(10)
#pickle.dump(driver.get_cookies() , open("cookies.pkl","wb"))
	
#print(driver.find_element_by_id("content").text) # bs4 기능 일부 지원
driver.close()
pdriver.close()