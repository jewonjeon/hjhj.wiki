import pyautogui
import time
import pyperclip

i = 0
while(i < 3):
    print(pyautogui.position())
    i= i + 1
pyautogui.moveTo(2278, 774, 0.2)
pyautogui.click()
좌표까지 움직이기
time.sleep(0.5)
pyperclip.copy("전제후 병@신새끼")
pyautogui.hotkey("ctrl","v")
time.sleep(0.5)
클립보드에 저장, 입력
pyautogui.write(["enter"])
time.sleep(1)
엔터 치기.
start_x= 1428
start_y=347
end_x=2261
end_y =  2241

import pyautogui
import time
import pyperclip

while(1):
    print(pyautogui.position())
    time.sleep(3)
컴퓨터 좌표값 구하기

import pyautogui
import time
import pyperclip

pyautogui.moveTo(2278, 774, 0.2)
pyautogui.click()

time.sleep(0.5)
pyperclip.copy("인천날씨")
pyautogui.hotkey("ctrl","v")
time.sleep(0.5)

위와 같은 방식으로 전개

pyautogui.write(["enter"])
time.sleep(1)


start_x= 1428
start_y=347
end_x=2261
end_y =  2241

pyautogui.screenshot('인천날씨.png', region = (start_x,start_y,end_x - start_x,end_y -start_y))
인천 날씨 저장하기

