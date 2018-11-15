# parser.py
import requests
import time
from bs4 import BeautifulSoup


def read_cafe(url):
	#context = ssl._create_unverified_context()
	
	try:
		req = requests.get(url, verify=False)
	except Exception as e:
		print (url)
		url = url.replace("https://","http://")
		req = requests.get(url, verify=False)
	
	html = req.text
	soup = BeautifulSoup(html, 'html.parser')
	# CSS Selector를 통해 html요소들을 찾아낸다.
	my_titles = soup.select(
		'head title'
	)

	my_title = my_titles[0]
	print (my_title.text)
	return my_title.text
	
def read_daum_cafe(url):
	#context = ssl._create_unverified_context()
	#req = requests.get(url, verify=False)
	
	try:
		req = requests.get(url, verify=False)
	except Exception as e:
		print (url)
		url = url.replace("http://","https://")
		req = requests.get(url, verify=False)
	
	html = req.text
	soup = BeautifulSoup(html, 'html.parser')
	# CSS Selector를 통해 html요소들을 찾아낸다.
	my_titles = soup.select(
		'div[class=wrap_tit]'
		)

	my_title = my_titles[0].h2
	print (my_title.text)
	return my_title.text
	
if __name__ == '__main__':
	
	f = open("Test.txt", 'r')
	lines = f.readlines()
	result = ""
	
	fw = open('result.txt','w')
	
	for line in lines:
		if 'cafe.daum' in line:
			line = line.replace("\n","")
			line = 'http://' + line
			#result.extend(read_daum_cafe(line))
			
			fw.write(read_daum_cafe(line).strip())
			
			fw.write('\n')
		else:
			line = line.replace("\n","")
			line = 'https://' + line
			#result.extend(read_cafe(line))
			try:
				fw.write(read_cafe(line).strip())
			except: 
				result = read_cafe(line).strip().encode('utf8').decode('utf8')
				fw.write(result)
			fw.write('\n')
			
		time.sleep(1)
	
	f.close()
	fw.close()
	
	
'''
with open(os.path.join(BASE_DIR, 'result.json'), 'w+') as json_file:
    json.dump(data, json_file)
'''
'''
for my_title in my_titles:
	my_img = my_title.img
	print (my_img)
'''