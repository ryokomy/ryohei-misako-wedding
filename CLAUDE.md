# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a simple redirect site for a wedding website. Currently, it only contains a Netlify `_redirects` file that redirects all traffic to an external wedding site at `https://ryohei-misako.weddingday.jp/`.

## Repository Structure

```
/
├── public/
│   └── _redirects    # Netlify redirect configuration (redirects to external wedding site)
└── .claude/         # Claude-specific settings
```

## Deployment

This site is deployed on Netlify. The `public/_redirects` file contains the redirect configuration:
- All requests to `/` are redirected to `https://ryohei-misako.weddingday.jp/` with a 301 permanent redirect

## Development Notes

### Current State
- This is a minimal setup with no build process, dependencies, or source code
- The repository serves only as a redirect to an external wedding website
- No package.json, node_modules, or build tools are configured

### If Converting to Full Website
Should this project evolve into a full wedding website, consider:
1. Initialize npm/yarn with `package.json`
2. Choose a framework (React, Next.js, Vue, etc.)
3. Set up build and development scripts
4. Configure linting and testing
5. Create proper directory structure for source code

## Git Information
- Repository: `git@github.com:ryokomy/ryohei-misako-wedding.git`
- Main branch: `main`