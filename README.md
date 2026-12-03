# 빛나는 일본어 · キラキラ日本語

JLPT N5~N1 상용한자 **2,136자**를 그림 조각(부수·구성 요소)으로 익히는 학습 사이트입니다.

- 🌐 **바로 보기:** <https://kangbitna90.github.io/kirakiranihongo/>
- 📱 모바일 Safari/Chrome 지원 · 설치 없이 브라우저에서 실행

## 들어 있는 것

- **한자 2,136자**: 급수(N5~N1)별 목록, 표기·음독·훈독·후리가나·한국어 뜻
- **그림 조각 색인**: 한자를 이루는 부품부터 익히는 방식, 부품별 색 구분과 획순 애니메이션
- **연상 그림**: N5~N3 중심 512×512 연상 그림과 해설
- **예문**: 한자별 단어·예문과 후리가나, 한국어 번역
- **암기 테스트**와 **랜덤 학습**

## 배포 구조 (정적 사이트 · 빌드 없음)

| 경로 | 내용 |
| --- | --- |
| `index.html` | 화면 틀(헤더·푸터·스크립트 로드) |
| `app.js` | 화면 렌더링·라우팅(`#/k/漢`, `#/n5` 등) |
| `style.css`, `parts.js` | 스타일, 그림 조각 데이터 |
| `data/index.js`, `data/k/*.js` | 한자 목록·한자별 상세(단어·예문) |
| `data/pics.js` | 연상 그림 해설 |
| `img/{코드포인트}.webp` | 연상 그림 (예: `img/67a0.webp` = 枠) |
| `audio/{해시앞2자}/{해시}.mp3` | 읽기 발음 음성 (파일명은 FNV-1a 64bit base36) |

GitHub Pages `main` 브랜치 루트에서 그대로 서비스됩니다(`.nojekyll` 포함).

## 데이터 출처

- [KANJIDIC2](https://www.edrdg.org/wiki/index.php/KANJIDIC_Project) — EDRDG, CC BY-SA 4.0
- [KanjiVG](https://kanjivg.tagaini.net/) — Ulrich Apel, CC BY-SA 3.0
- [libhangul hanja.txt](https://github.com/libhangul/libhangul) — Choe Hwanjin, BSD
- [JMdict](https://www.edrdg.org/jmdict/j_jmdict.html) — EDRDG, CC BY-SA 4.0
- 예문 일부 [Tatoeba](https://tatoeba.org/) — CC BY 2.0 FR

---

기획·제작: 개인 프로젝트 (2026)
