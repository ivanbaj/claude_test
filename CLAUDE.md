# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

- `npm run build` - Compile TypeScript to JavaScript
- `npm run dev` - Watch mode (recompiles on file changes)
- `npm start` - Run the compiled application

## Architecture

TypeScript Node.js project with source in `src/` and compiled output in `dist/`. Uses NodeNext module resolution with strict type checking.

## Code Style

- Always apply appropriate types to function arguments
