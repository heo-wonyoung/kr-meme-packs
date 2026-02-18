# kr-meme-packs

한국 밈 사운드 팩 for [PeonPing](https://github.com/PeonPing/peon-ping).

## Packs

### kr_kdh - 김동현 밈 (Stun Gun KDH)

UFC 파이터 김동현의 매미킴TV 밈 사운드 팩.

| 이벤트 | 대사 | 파일명 |
|---|---|---|
| `session.start` | "굿 파트너" | `good_partner.mp3` |
| `session.start` | "여기서 제일 잘하는 사람이야" | `best_here.mp3` |
| `task.acknowledge` | "스트롱 스트롱" | `strong_strong.mp3` |
| `task.acknowledge` | "기술적으로 부드럽게" | `smooth_technical.mp3` |
| `task.complete` | "운동 많이 된다" | `undong_mani.mp3` |
| `task.complete` | "진짜 도움 많이 되고 있어" | `doum_mani.mp3` |
| `task.complete` | "예술이다 예술" | `yesul_yesul.mp3` |
| `task.complete` | "대화가 된다" | `daehwa_doenda.mp3` |
| `task.error` | "오늘 스트레스 많이 받을 거야" | `stress_mani.mp3` |
| `task.error` | "그런 스트레스도 필요하다" | `stress_pilyohada.mp3` |
| `task.error` | "오늘 자기 전에 생각 많이 날 거야" | `jagi_jeon.mp3` |
| `input.required` | "체력전으로 가야지" | `cheryeokjeon.mp3` |
| `input.required` | "상대 세게 나온다" | `sangdae_sege.mp3` |
| `resource.limit` | "지금 스트레스 되게 받는다" | `stress_jigeum.mp3` |
| `user.spam` | "한 판 쉴래? 근데 남들은 안 쉬어" | `hanpan_swillae.mp3` |

## 사운드 파일 추출 방법

유튜브(매미킴 TV)에서 ffmpeg으로 추출:

```bash
yt-dlp -f bestaudio "영상URL" -o source.webm
ffmpeg -i source.webm -ss 00:01:23 -t 2 -vn -acodec libmp3lame -q:a 4 sounds/파일명.mp3
```

**요구사항:** MP3, 파일당 1MB 이하, 1~3초

## 설치

[heo-wonyoung/peon-ping](https://github.com/heo-wonyoung/peon-ping) 포크를 통해 자동 설치됩니다:

```bash
brew install heo-wonyoung/tap/peon-ping
```

또는 수동 설치:

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/heo-wonyoung/peon-ping/main/install.sh)
```

## 라이선스

CC-BY-NC-4.0
