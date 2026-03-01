# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

코스트코 세일 블로그 스크래퍼 — 블로그에 올라온 코스트코 세일 사진을 크롤링하고 AI로 분석하여 엑셀로 정리하는 웹앱.

## Commands

- `npm start` or `node server/index.js` — 서버 시작 (localhost:3000)
- `npm install` — 의존성 설치

## Tech Stack

- Server: Node.js + Express (server/index.js)
- Client: Vanilla HTML/CSS/JS (public/)
- Packages: express, dotenv, cors

## Architecture

3단계 위저드 형태의 SPA. CSS 클래스 토글(`.active`)로 화면 전환.

- **Screen 1** (URL 입력) → **Screen 2** (분석 진행) → **Screen 3** (결과/다운로드)
- 클라이언트 JS (`public/app.js`): `showStep1()`, `showStep2()`, `showStep3()` 함수로 단계 전환
- API routes (`server/routes/api.js`): POST `/api/scrape`, `/api/analyze`, `/api/export` (stub handlers)
- Express가 `public/` 폴더를 정적 서빙

## Environment

- `.env` 파일에 `ANTHROPIC_API_KEY` 설정 필요
