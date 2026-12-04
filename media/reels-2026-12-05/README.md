# 2026-12-05 릴스: 같은 블록으로 크리스마스 집 4채

상태: 4개 언어 시안 완성, 게시 전 (사용자 OK 대기). 가격 표시 없음, 광고 없음.

파일: reel-xmas-village-<ko|en|ja|tw>.mp4 (1080x1920, 30fps, 27초).
흐름: 완성된 집 4채가 먼저 뜸("같은 블록으로 크리스마스 집 4채") → 집마다 장갑이 톡톡 눌러 10단계로 올라가고 360도 한 바퀴(굴뚝 오두막, 종탑 집, 날개 달린 2층집, 발코니 집) → 4채가 함께 돌며 "블록은 같아도 모양은 다 달라요" → 끝 화면 "내 크리스마스 집은 어떤 모양?" houscaper.xyz.
음악: 앱의 크리스마스 스타일 BGM(public/sound/music/christmas.mp3, 5초부터, 직접 만든 곡).
집 모양: reels-2026-11-07/shapes 의 A, C, D, E (11/7에 겹침 0 확인한 모양, F는 11/7 릴스에서 사용).

만든 방법: houscaper-app main(6dc9c20)에 src/Scene-capture.patch(캡처 카메라 ?tgt, window.__az, 커밋 안 함) 적용 후 build, next start -p 3000. src/gen.py 로 높이별 10단계 프로젝트 생성, src/cap.mjs 로 단계별 1장과 360도 72장 촬영(1400px, 프레임당 1~3초), webp 1000px 변환 후 src/reel18.html 을 render.mjs 로 렌더(4개 언어 동시 약 2분).

## 캡션
KO: 같은 블록인데 크리스마스 집이 4채, 모양은 전부 달라요. 톡톡 누르면 한 칸씩 올라가고, 다 지으면 레이저로 자를 도면이 바로 나와요. 내 크리스마스 집은 어떤 모양일까요? 로그인 없이 바로. houscaper.xyz/?start=christmas
#크리스마스 #미니어처하우스 #레이저커팅 #크리스마스장식 #DIY
EN: Same blocks, four Christmas houses, and no two look alike. Tap and it grows block by block, then get the laser-cut drawings right away. What will yours look like? No sign-up. houscaper.xyz/?start=christmas
#christmas #christmasdecor #miniaturehouse #lasercut #diy
JA: 同じブロックでクリスマスの家を4軒、形はぜんぶ違います。タップするだけでひとマスずつ建って、できあがったらレーザーで切れる図面がすぐ出ます。あなたならどんな家を建てる？登録なしですぐ。houscaper.xyz/?start=christmas
#クリスマス #ミニチュアハウス #レーザーカット #クリスマス飾り #ハンドメイド
TW: 同樣的方塊蓋出4棟聖誕小屋，造型都不一樣。點一點就一格一格蓋起來，蓋好直接生成雷射切割圖紙。你的聖誕小屋會是什麼樣子？免註冊，立即開始。houscaper.xyz/?start=christmas
#聖誕節 #聖誕裝飾 #微縮模型 #雷射切割 #手作

## Shorts 제목
KO 같은 블록으로 크리스마스 집 4채 #shorts / EN Same blocks, 4 Christmas houses #shorts / JA 同じブロックでクリスマスの家を4軒 #shorts / TW 同樣的方塊蓋出4棟聖誕小屋 #shorts
