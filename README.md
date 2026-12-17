# fluent-korean-skill

Claude가 의미가 명확한 한국어 문장을 쓰도록 하는 지침을 Claude Skill 형태로 묶은 저장소입니다. Claude가 한국어로 답변하거나 한국어 결과물을 작성할 때 이 Skill을 불러와서 지침을 적용합니다.

## 출처

이 Skill의 본문은 [snflkd/fluent-korean](https://github.com/snflkd/fluent-korean)의 [`plugins/fluent-korean/output-styles/fluent-korean-not-coding.md`](https://github.com/snflkd/fluent-korean/blob/main/plugins/fluent-korean/output-styles/fluent-korean-not-coding.md)를 가져온 것입니다. 원본 디렉터리는 [`plugins/fluent-korean/output-styles/`](https://github.com/snflkd/fluent-korean/tree/main/plugins/fluent-korean/output-styles)입니다.

원본은 Claude Code의 output-style로 배포됩니다. 이 저장소에서는 frontmatter만 Skill 형식(`name`, `description`)으로 바꾸었고, 지침 본문은 수정하지 않았습니다. 원본은 MIT 라이선스(Copyright (c) 2026 snflkd)이며, 같은 라이선스 전문을 [`LICENSE`](LICENSE)에 포함했습니다.

지침이 왜 필요한지, 어떤 원리로 동작하는지는 원본 저장소의 README를 참고해 주세요.

## 설치 방법

### Claude Code (마켓플레이스)

이 저장소는 플러그인 마켓플레이스 형식을 갖추고 있으므로, 파일을 내려받지 않고 GitHub에서 바로 설치할 수 있습니다.

Claude Code에서는 아래 명령어 한 줄을 입력합니다.

```
/plugin install fluent-korean-skill --marketplace gws8820/fluent-korean-skill
```

이전 버전의 Claude Code라면 두 줄로 나누어 입력합니다.

```
/plugin marketplace add gws8820/fluent-korean-skill
/plugin install fluent-korean-skill@fluent-korean-skill
```

### claude.ai (zip 업로드)

1. [Releases](https://github.com/gws8820/fluent-korean-skill/releases/latest)에서 `fluent-korean.zip`을 내려받습니다.
2. Claude 설정의 Skills 메뉴에서 업로드 버튼을 눌러 zip 파일을 올립니다.
3. 목록에서 `fluent-korean`이 켜져 있는지 확인합니다.

개인 선호나 메모리에 같은 지침을 넣어 두었다면, Skill을 설치한 뒤에 그 내용을 지워야 지침이 두 번 들어가지 않습니다.

### 직접 복사

[`plugins/fluent-korean-skill/skills/fluent-korean`](plugins/fluent-korean-skill/skills/fluent-korean) 폴더를 `~/.claude/skills/`(모든 프로젝트) 또는 프로젝트의 `.claude/skills/`에 복사해도 됩니다.

Claude Code에서 코딩 작업을 주로 한다면, 원본 저장소의 output-style 플러그인을 쓰는 편이 지침을 더 일관되게 적용합니다.

## 라이선스

[MIT](LICENSE)
