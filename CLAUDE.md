# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

- `npm run dev` — 개발 서버 실행
- `npm run build` — 프로덕션 빌드
- `npm run start` — 프로덕션 서버 실행
- `npm run lint` — ESLint 실행 (eslint-config-next core-web-vitals + typescript 규칙 적용)

## Tech Stack

- **Next.js 16** (App Router) + React 19 + TypeScript
- **Tailwind CSS v4** (PostCSS 플러그인 방식, `@tailwindcss/postcss`)
- ESLint 9 (flat config, `eslint.config.mjs`)

## Architecture

- App Router 사용 (`app/` 디렉토리)
- `@/*` 경로 별칭으로 프로젝트 루트 기준 import 가능 (`tsconfig.json` paths)
- 폰트: Geist Sans / Geist Mono (next/font/google, CSS 변수 방식)
- `next.config.ts`에 별도 설정 없음 (기본 설정)
