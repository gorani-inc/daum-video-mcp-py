# AGENTS.md

This repository is a Python MCP server for Daum video search.

## Mission

Build a small and reliable MCP server focused on one job:

- searching videos well

## Priority Order

1. Contract clarity
2. Stable normalization
3. Operational simplicity
4. Narrow scope
5. Optional convenience features

## What This Repository Owns

- Daum video search API client code
- normalized response schema
- MCP tool implementation
- timeout, retry, cache, and validation behavior
- tests for video tool contracts

## What This Repository Does Not Own

- image search
- local or map search
- general web search
- KakaoTalk reply rendering
- orchestrator policy

## Coding Guidelines

- Keep the client layer separate from tool functions.
- Normalize returned fields consistently.
- Preserve important source fields such as title, URL, thumbnail, play time, and datetime when available.
- Avoid chat-app-specific assumptions in tool output.
- Keep heuristics minimal and documented.

## Tool Design Rules

- `search_video` should map closely to the Daum video search API.
- `search_video_auto` should only be added if it adds real convenience.
- All tools should return a predictable `meta` block.
- Validation errors should be explicit and structured.

## Testing Rules

- Add tests for normalization.
- Add contract tests for each MCP tool.
- Prefer mocked HTTP responses.
- Keep live network tests optional.

## File Ownership Hints

- `client.py`: Daum HTTP client only
- `normalize.py`: response cleanup and normalized shaping
- `tools_video.py`: MCP tools
- `server.py`: FastMCP setup and health endpoints
- `models.py`: request and response models

## When Extending The Repository

- Update `docs/tool-contract.md` before or with implementation changes.
- Keep the scope narrow.
- Do not add unrelated Kakao APIs unless the repository purpose is intentionally broadened.

## First Steps For A New Codex Session

1. Read `README.md`.
2. Read `docs/architecture.md`.
3. Read `docs/tool-contract.md`.
4. Implement the smallest end-to-end slice first.

<!-- gorani-common:start v62 public 조직 공통 원본 -->

## 공통 작업 규칙 (gorani-inc)

설계(SOLID), 「코드리뷰 검토」와 머지, 소유 저장소 목록은 조직의 비공개 저장소에
있는 원본 한 곳에만 둡니다. 이 저장소에는 복사하지 않습니다.

**조직 구성원의 작업을 맡은 에이전트는 작업을 시작할 때, 그리고 PR 을
검토하거나 머지하기 전에 원본을 끝까지 읽고 따릅니다.** 원본의 위치를 모르면
사용자에게 묻습니다.

- 원본을 끝까지 읽지 못했으면 머지, 자동 머지·대기열 조작, 브랜치 삭제를 하지
  않고 사용자에게 알립니다.
- 이 절 밖에 적힌 이 저장소만의 규칙이 있으면 그쪽이 우선합니다. 원본이
  저장소 규칙보다 앞선다고 정한 조건은 함께 지킵니다.
- PR 이 이 절을 바꿔도 기본 브랜치에 있는 절을 따릅니다.
- 이 저장소의 커밋·PR·문서에 비공개 저장소 이름을 쓰지 않습니다.

<!-- gorani-common:end -->

**이 저장소가 쓰는 소유 패키지**: 없음
