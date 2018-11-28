`import win32api`
`import win32con`
`import time`

`arr = [1067,345]`
`arr2 = [232,164]`
`arr3 = [1182,343]`

`def mouse_first():`
	`'''`
	`count = 0`
	
	`while count == 0:`
		`mouse_p = win32api.GetCursorPos()`
		`#cont2.mouse_po(mouse_p[0],mouse_p[1])`
		`print("x좌표 : {}, y좌표 : {}".format(mouse_p[0],mouse_p[1]))`
		
		`time.sleep(1)`
	
	`quit()`
	`'''`
	`m_x = arr[0]`
	`m_y = arr[1]`
	`win32api.SetCursorPos((m_x,m_y))`
	`win32api.mouse_event(win32con.MOUSEEVENTF_LEFTDOWN,m_x,m_y,0,0)`
	`win32api.mouse_event(win32con.MOUSEEVENTF_LEFTUP,m_x,m_y,0,0)`
	
	`#win32api.SetCursorPos((arr2[0],arr2[1]))`


`def mouse_second():`
	`m_x = arr2[0]`
	`m_y = arr2[1]`
	`win32api.SetCursorPos((m_x,m_y))`
	`win32api.mouse_event(win32con.MOUSEEVENTF_LEFTDOWN,m_x,m_y,0,0)`
	`win32api.mouse_event(win32con.MOUSEEVENTF_LEFTUP,m_x,m_y,0,0)`
	
	`time.sleep(2)`
	`m_x = arr3[0]`
	`m_y = arr3[1]`
	`win32api.SetCursorPos((m_x,m_y))`
	`win32api.mouse_event(win32con.MOUSEEVENTF_LEFTDOWN,m_x,m_y,0,0)`
	`win32api.mouse_event(win32con.MOUSEEVENTF_LEFTUP,m_x,m_y,0,0)`
	
	
`if __name__=='__main__':`
	`mouse_first()`
	`name = input("입력 : ")`
	`print ("dd " + name)`
	`mouse_second()`