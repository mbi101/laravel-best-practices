<div align="center">

# Laravel Best Practices

**Short, copy-ready Laravel patterns used in real production projects.**

<p>
  <img src="https://img.shields.io/badge/Laravel-11%2B-FF2D20?style=flat-square&logo=laravel&logoColor=white" alt="Laravel 11+" />
  <img src="https://img.shields.io/badge/PHP-8.2%2B-777BB4?style=flat-square&logo=php&logoColor=white" alt="PHP 8.2+" />
  <img src="https://img.shields.io/badge/tips-10-84CC16?style=flat-square" alt="10 tips" />
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square" alt="PRs welcome" />
</p>

</div>

---

## Why this repo?

Most Laravel projects don't fail because of the framework. They get hard to maintain because of fat controllers, N+1 queries, magic strings and missing tests.

This repo collects the patterns I apply on every project as a team lead. Each tip is **one page**: the rule, why it matters, and a minimal example you can paste into your code today.

## Who is this for?

| You are... | You'll get... |
| --- | --- |
| 🧑‍🎓 **A junior Laravel developer** | A clear picture of how production code is structured beyond the docs |
| 👨‍💻 **A mid-level developer** | Quick reminders and patterns to clean up existing code |
| 🧑‍✈️ **A team lead or reviewer** | A shared reference to link in code reviews instead of re-explaining |
| 📱 **A mobile or frontend developer** | An idea of how a clean Laravel API is built, so you know what to expect from the backend |
| 🏢 **A team starting a new project** | A ready-made checklist of conventions to agree on from day one |

## How to use it

- **Learning:** read the tips in order. Each one takes under 2 minutes.
- **Code review:** link the tip directly in a PR comment, e.g. *"see [Avoid N+1 Queries](tips/05-eager-loading.md)"*.
- **New project:** go through the [checklist](#project-checklist) before the first release.

## Tips

| # | Tip | Category | Solves |
| --- | --- | --- | --- |
| 01 | [Thin Controllers](tips/01-thin-controllers.md) | Architecture | Controllers with hundreds of lines |
| 02 | [Form Requests](tips/02-form-requests.md) | Validation | Validation and authorization mixed into controllers |
| 03 | [Service Layer](tips/03-service-layer.md) | Architecture | Business logic you can't reuse or test |
| 04 | [API Resources](tips/04-api-resources.md) | API | Leaking database columns in JSON responses |
| 05 | [Avoid N+1 Queries](tips/05-eager-loading.md) | Performance | Slow pages that run hundreds of queries |
| 06 | [Rate Limiting](tips/06-rate-limiting.md) | Security | Brute-force attacks on login and OTP endpoints |
| 07 | [Queue Slow Work](tips/07-queues.md) | Performance | Slow requests waiting on emails and notifications |
| 08 | [Use Enums for Statuses](tips/08-enums.md) | Code quality | Typos in magic status strings |
| 09 | [Read Config, Not env()](tips/09-config-not-env.md) | Configuration | `null` values after `php artisan config:cache` |
| 10 | [Feature Tests for APIs](tips/10-feature-tests.md) | Testing | Breaking endpoints without noticing |

## Project checklist

- [ ] Controllers only receive the request, call a service and return a response
- [ ] Every write endpoint has a Form Request
- [ ] Multi-step writes run inside `DB::transaction()`
- [ ] API responses go through API Resources
- [ ] `Model::preventLazyLoading()` is on outside production
- [ ] Login, OTP and password reset routes are rate limited
- [ ] Emails and notifications are queued
- [ ] Statuses and types are backed enums
- [ ] `env()` is only called inside `config/`
- [ ] Every endpoint has at least one feature test

## Contributing

Found a mistake or have a pattern that saved you in production? Contributions are welcome.

1. Fork the repo and create a branch.
2. Add your tip as `tips/NN-short-name.md` using the same format: **title, one-line rule, example**.
3. Add it to the table above and open a pull request.
4. Once it's merged, add yourself to the Contributors list below.

## Contributors

- [@mbi101](https://github.com/mbi101) — Mahmoud Ben Ibrahim
- [@mosaber305](https://github.com/mosaber305)

---

<div align="center">

Made by [Mahmoud Ben Ibrahim (MBI)](https://mbitech.net/) · ⭐ Star the repo if it helped you

</div>
