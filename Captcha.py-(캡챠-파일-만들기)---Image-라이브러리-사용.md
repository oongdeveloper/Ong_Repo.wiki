'''from captcha.image import ImageCaptcha

image = ImageCaptcha(fonts=['/path/A.ttf', '/path/B.ttf'])

data = image.generate('1234')
image.write('1234', '1234.png')
'''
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

def OCR(imagefile):
	img = Image.open(imagefile)
	text = image_to_string(img)
	print (text)

def generate_captcha(PATH=PWD):
	'''Parameters:
        PATH - path to where captha image will be stored
    Description:
        using PIL, generate captcha image and its value and return them.
        generated captha image is not encrypted,
        this module simply generate a image for the random character value
        if you want to encrypting captcha library,
        you should find other library like python-recaptcha or something.
    '''
	#with NamedTemporaryFile(suffix='.jpg', dir=str(PATH)+'/capcha', delete=False) as fp:
	im = Image.new("RGB", (WIDTH, HEIGHT), (R, G, B))
	draw = ImageDraw.Draw(im)
	font = ImageFont.truetype(FONT_FILE , FONT_SIZE, encoding='unic')
		
	value = ''.join(random.sample(POOL, LENGTH))
	col = (random.randrange(0,255), random.randrange(0,255), random.randrange(0,255))
	
		
	#draw.text((5, 1), value, font=font, fill=col)
	#im = im.rotate(15, expand =1)
	im.save(str(PATH)+'/capcha/'+value+'.jpg','JPEG')
	return im, value
if __name__ == '__main__':
	#for i in range(0,50):
	OCR('4SXTZE.jpg')
	#print (generate_captcha())