# topic-to-kinetic-video

주제 하나만 받아 **조사 → 대본 작성 → 대본 한 줄·단어 단위 키네틱 애니메이션 영상**까지 만드는 Claude 스킬입니다.
제작 전에 영상 길이·성우 여부·스타일(화면비 포함)을 먼저 묻고, 답을 받은 뒤 대본 확정과 렌더를 진행합니다.

*A Claude skill that turns a single topic into a researched script and a line/word-level kinetic animation video, asking for length, voice and style first.*

## 구성
| 경로 | 내용 |
|---|---|
| `SKILL.md` | 스킬 문서 (사전 질문, 조사, `script.json` 대본 형식, 음성 타이밍, 애니메이션 원칙, 검수·전달) |

## 산출물
`final.mp4`, `script.json`, `research.md`(출처), `subtitles.srt`(성우 사용 시), 썸네일 1장

## 함께 쓰는 스킬
- [explainer-motion-video](../explainer-motion-video): 렌더 파이프라인 재사용
- [orchestra-bgm](../orchestra-bgm): 저작권 걱정 없는 합성 BGM
