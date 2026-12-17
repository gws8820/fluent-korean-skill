# fluent-korean-skill

Claude가 의미가 명확한 한국어 문장을 쓰게 하는 Skill입니다.

## 왜 필요한가

LLM은 한국어로 답할 때 조사와 어미를 빼먹고, 명사형으로 문장을 끝내고, 일반적인 단어 자리에 비유적인 단어를 씁니다. 토큰을 아끼도록 간결하게 말하게 설정된 코딩 에이전트에서는 이 현상이 더 심합니다. 이런 문장은 읽는 사람이 의미를 해석하는 데 더 많은 노력이 들고, 뜻을 잘못 이해할 위험도 있습니다. 한국어로 만든 결과물의 완성도도 함께 떨어집니다.

이 Skill은 Claude가 한국어로 답할 때 문장 성분을 생략하지 않고, 완결된 문장으로 끝맺고, 통용되는 어휘를 쓰도록 지시합니다.

## 설치 방법

Claude 플러그인 디렉터리에 등록되어 있습니다.

### Claude 앱 (웹, 데스크톱, 모바일)

사이드바의 **Plugins**에서 `Fluent Korean Skill`을 검색해 설치합니다.

### Claude Code

`/plugin`의 **Discover** 탭에서 `Fluent Korean Skill`을 검색해 설치합니다. 명령어로도 설치할 수 있습니다.

```
/plugin install fluent-korean-skill --marketplace gws8820/fluent-korean-skill
```

## 출처

[snflkd/fluent-korean](https://github.com/snflkd/fluent-korean)의 `plugins/fluent-korean/output-styles/fluent-korean-not-coding.md`를 가져왔습니다.

## 라이선스

[MIT](LICENSE)
