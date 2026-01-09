# 퍼즐 게임 - 라즈베리파이 실행 가이드

## ⚡ 빠른 시작 (라즈베리파이 4 + 480x800 화면)

```bash
# USB에서 라즈베리파이로 복사
cp -r /media/pi/USB이름/* ~/puzzle-game/

# 전체화면으로 실행
chromium-browser --kiosk --window-size=480,800 ~/puzzle-game/index.html
```

---

## 📁 USB로 파일 옮기기

### 1단계: 맥에서 USB에 파일 복사
1. USB를 맥에 연결합니다
2. Finder에서 USB 드라이브를 엽니다
3. `/Users/yukim/Desktop/game/` 폴더에서 다음 파일들을 USB로 드래그:
   - `index.html` (게임 파일)
   - `image/` 폴더 전체 (모든 이미지 포함)
4. 복사가 완료되면 USB를 안전하게 제거합니다 (우클릭 > 꺼내기)

### 2단계: 폴더 구조 확인
USB에 다음과 같은 구조로 저장되어야 합니다:
```
USB/
├── index.html
└── image/
    ├── 1.png
    ├── 2.png
    ├── 3.png
    ├── 4.png
    ├── 5.png
    ├── 6+.png
    ├── 7.png
    ├── 8.png
    ├── 9.png
    ├── 10.png
    ├── 11.png
    ├── 12.png
    └── 13.png
```

### 3단계: 라즈베리파이에 USB 연결
1. USB를 라즈베리파이에 연결합니다
2. 자동으로 `/media/pi/` 경로에 마운트됩니다

## 🥧 라즈베리파이에서 실행하기

### 방법 1: 파일 탐색기에서 실행 (간단)
1. USB를 라즈베리파이에 연결합니다
2. 파일 탐색기를 엽니다
3. USB 드라이브를 찾습니다 (보통 `/media/pi/USB이름/`)
4. `index.html` 파일을 더블클릭합니다
5. Chromium 브라우저가 자동으로 열립니다

### 방법 2: 터미널에서 실행
```bash
# USB가 자동으로 마운트된 경로 확인
ls /media/pi/

# Chromium으로 파일 열기 (USB 이름에 맞게 수정)
chromium-browser --kiosk /media/pi/USB이름/index.html
```

### 방법 3: 라즈베리파이에 파일 복사 후 실행
```bash
# USB에서 홈 디렉토리로 복사
cp -r /media/pi/USB이름/* ~/game/

# 브라우저로 열기
chromium-browser --kiosk ~/game/index.html
```

## 🖥️ 세로 화면 설정

### 라즈베리파이 화면 회전 설정
1. 터미널을 엽니다
2. 설정 파일을 편집합니다:
```bash
sudo nano /boot/config.txt
```

3. 다음 줄을 추가합니다 (세로 화면):
```
# 90도 회전 (세로)
display_rotate=1

# 또는 270도 회전
display_rotate=3
```

4. 저장하고 종료: `Ctrl+X`, `Y`, `Enter`
5. 라즈베리파이를 재부팅합니다:
```bash
sudo reboot
```

### 회전 옵션
- `display_rotate=0` : 회전 없음 (가로)
- `display_rotate=1` : 90도 회전 (세로)
- `display_rotate=2` : 180도 회전 (가로 반대)
- `display_rotate=3` : 270도 회전 (세로 반대)

## 🎮 게임 사용법

### 기본 작동
- **시작**: 페이지가 로드되면 퍼즐 조각들이 자동으로 움직입니다
- **멈추기**: 화면 아무 곳이나 클릭/터치하면 퍼즐이 멈춥니다
- **퍼즐 맞추기**: 퍼즐 조각을 드래그하여 원하는 위치에 배치합니다
- **화면보호기 모드**: 30초 동안 클릭/터치가 없으면 퍼즐이 다시 자동으로 움직입니다

### 터치스크린 사용
- 라즈베리파이에 터치스크린이 연결되어 있으면 터치로 조작 가능합니다
- 퍼즐을 손가락으로 드래그할 수 있습니다

## 🔧 전체화면 모드 (키오스크 모드)

부팅 시 자동으로 전체화면으로 실행하려면:

```bash
# autostart 설정 파일 편집
sudo nano /etc/xdg/lxsession/LXDE-pi/autostart
```

다음 줄을 추가:
```
@chromium-browser --kiosk --disable-restore-session-state /home/pi/game/index.html
```

## 📱 480x800 화면 최적화

이 게임은 **라즈베리파이 4 + 480x800px 세로 화면**에 최적화되어 있습니다.

### 화면 크기 설정
게임은 자동으로 화면 크기를 감지하여 이미지 크기를 조정합니다:
- **480x800 (라즈베리파이)**: 이미지가 화면에 맞게 자동 축소
- **태블릿/모바일**: 중간 크기로 조정
- **데스크톱**: 큰 화면에 맞게 조정

### Chromium 해상도 설정
전체화면 모드에서 정확한 해상도로 실행:
```bash
chromium-browser --kiosk --window-size=480,800 /home/pi/game/index.html
```

## 💡 팁

1. **성능 최적화**: 라즈베리파이 4 권장 (3도 가능하지만 약간 느림)
2. **전원 관리**: 화면보호기를 끄려면 `sudo apt-get install xscreensaver`
3. **자동 시작**: 위의 키오스크 모드 설정으로 부팅 시 자동 실행
4. **마우스 커서 숨기기**: 
   ```bash
   sudo apt-get install unclutter
   unclutter -idle 0
   ```
5. **480x800 화면**: 세로 화면으로 자동 최적화됨

## 🐛 문제 해결

### 이미지가 안 보일 때
- image 폴더가 index.html과 같은 위치에 있는지 확인
- 이미지 파일 이름이 정확한지 확인 (대소문자 구분)

### 터치가 안 될 때
- 터치스크린 드라이버가 설치되어 있는지 확인
- `xinput list`로 터치 장치 확인

### 화면이 안 돌아갈 때
- `/boot/config.txt` 파일 확인
- 재부팅 후에도 적용이 안 되면 `display_hdmi_rotate` 사용 시도

## 📝 파일 정보
- **게임 파일**: index.html (단일 HTML 파일)
- **이미지**: 13개의 PNG 파일
- **인터넷 연결**: 필요 없음 (오프라인 실행 가능)

