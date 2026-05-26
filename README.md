# opencode-translate-ko

[opencode](https://opencode.ai)용 한국어 ↔ 영어 번역 브릿지 플러그인입니다.

한국어로 입력하면 메인 모델에 전달되기 전에 영어로 번역하고(모델은 깔끔한
영어 컨텍스트만 받음), 모델의 영어 응답은 사용자에게 보이기 전에 다시
한국어로 번역합니다.

```
사용자 (한국어)
   │ chat.message 훅 → Anthropic Haiku → 영어
   ▼
메인 모델 (예: opencode/claude-opus-4-7)  ← 영어만 처리
   │
   ▼ experimental.text.complete 훅 → Anthropic Haiku → 한국어
사용자 (한국어)
```

코드 블록, 인라인 코드, URL은 번역 전에 플레이스홀더로 마스킹했다가
번역 후 복원되므로, 번역기가 코드를 변형시키지 않습니다.

## 요구 사항

- opencode `>= 1.15`
- Anthropic API 키 (번역에만 사용, `claude-haiku-4-5` 모델)

메인 코딩 모델은 opencode에 이미 설정해둔 모델(예: `opencode/claude-opus-4-7`)을
그대로 사용합니다. 플러그인이 변경하지 않습니다.

## 설치

1. 플러그인 파일을 글로벌 플러그인 디렉토리에 저장합니다:

   ```sh
   mkdir -p ~/.config/opencode/plugins
   curl -fsSL https://raw.githubusercontent.com/42tape/opencode-translate-ko/main/translate-ko.ts \
     -o ~/.config/opencode/plugins/translate-ko.ts
   ```

   특정 프로젝트에서만 쓰려면 프로젝트 루트의 `.opencode/plugins/translate-ko.ts`에
   저장하세요.

2. opencode 설정 디렉토리에 플러그인 SDK를 설치합니다 (최초 1회):

   ```sh
   cd ~/.config/opencode
   npm init -y >/dev/null
   npm install @opencode-ai/plugin
   ```

3. Anthropic API 키를 설정합니다:

   ```sh
   export ANTHROPIC_API_KEY=sk-ant-...
   ```

   영구적으로 적용하려면 `~/.zshrc` 또는 `~/.bashrc`에 추가하세요.

4. opencode를 재시작합니다.

끝입니다. opencode는 시작 시 `~/.config/opencode/plugins/` 또는
`.opencode/plugins/` 아래의 모든 `.ts` / `.js` 파일을 자동으로 로드합니다.

## 참고 사항

- 모든 사용자 입력과 모든 어시스턴트 응답이 Anthropic Haiku로 전송되어
  번역됩니다. 메인 모델 사용량과 별개로 추가 토큰 비용이 발생합니다.
- `ANTHROPIC_API_KEY`가 설정되어 있지 않으면 플러그인은 조용히 원문을
  그대로 통과시킵니다 — opencode는 정상 작동하고, 번역만 안 됩니다.
- 어시스턴트 응답에 한글이 단 한 글자라도 섞여 있으면 영어→한국어 번역
  단계는 건너뜁니다 (혼합 텍스트의 이중 번역 방지).

## 라이선스

[The Unlicense](./LICENSE) — 퍼블릭 도메인, 자유롭게 사용하세요.
