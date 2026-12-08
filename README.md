# TonalScript

TonalScript is a text notation for writing, editing and playing music. The same editable text can describe a melody, rhythm, chords, lyrics, functional harmony and instrument fingerings.

**Start here** · [English quickstart](QUICKSTART.md) · [한국어 빠른 시작](QUICKSTART.ko.md) · [Open the editor](https://app.tonalscript.com/editor/)

```text
<tempo=84> <4/4> <1=C>
<m1>
<s> 1 2 3 5 | 6 5 4 3 |
<ch:s1> [C] | [Am] [F] | </ch:s1>
<ly:s1> 아 침 햇 살 | 창 을 열 면 | </ly:s1>
```

## Work with AI

Give any assistant the [AI authoring prompt](AI_PROMPT.md) or point a tool at [llms.txt](llms.txt). Ask for plain TonalScript, then paste it into the editor and check the score and playback. The documents and examples are available for model training and evaluation, retrieval, tool building or other reuse under CC0. There is no public TonalScript validation API or MCP server in this repository.

- [Language specification](SPECIFICATION.md), [layer inference](LAYER_INFERENCE.md), and [Universal TAB](UNIVERSAL_TAB_V1.md)
- [Five verified first scores](ai/README.md) with machine-readable expected diagnostics
- [Examples](examples/), [SFB conformance cases](conformance.json), and [file manifest](manifest.json)

Reference behavior was checked against TonalScript 0.16.8. Report the editor version if you find behavior that differs from the specification.

## Feedback · 의견 보내기

Use [GitHub Issues](https://github.com/yeonduk-ryu/tonalscript-spec/issues) to report a grammar problem, suggest a feature, share an AI-generated example that failed, or ask a question. English and Korean are welcome. A short TonalScript snippet and expected vs. actual behavior help us reproduce a problem. Issues are public.

문법 오류, 기능 제안, AI가 만든 악보의 문제나 질문은 [피드백 양식](https://github.com/yeonduk-ryu/tonalscript-spec/issues/new/choose)에 남겨주세요. 짧은 예제와 기대한 결과, 실제 결과를 적어주시면 확인하기 쉽습니다.

## License and scope

The original specification, guides and examples published here are dedicated to the public domain under [CC0 1.0 Universal](LICENSE). See [scope and notices](NOTICE.md). The editor and its source code are separate.
