# TakoTally Team Style Guide

## Naming

- Use lower camel case for JavaScript variables and functions.
- Use Pascal case for Deno and SQL helper types.
- Use snake case for database tables and columns.
- Use descriptive names that match the inventory concept.

## Formatting

- Keep existing indentation and file formatting consistent.
- Wrap complex HTML templates for readability.
- Use blank lines to separate setup, loading, rendering, and persistence sections.
- Prefer focused tests after code changes.

## Structure

- Keep shared state and persistence helpers near the inventory state they manage.
- Put Supabase calls in dedicated load or save helpers.
- Keep page rendering separate from inventory calculation and persistence.
- Keep database changes in timestamped SQL files under `supabase/migrations/`.

## Error handling

- Do not expose raw database or credential errors to users.
- Use descriptive errors for data integrity failures.
- Catch save and network failures at the action boundary.
- Preserve existing inventory data if a reload or save fails.
- Disable network-required actions while offline.

## Comments and documentation

- Comment non-obvious validation, synchronization, and ownership logic.
- Use JSDoc for public functions and important helper functions.
- Update `README.md` when setup or deployment requirements change.
- Do not commit service-role keys or environment secrets.

## Git and pull requests

- Work in `feature/<description>` or `fix/<description>` branches.
- Make small commits with imperative commit messages.
- Open a pull request with a summary and test steps.
- Request at least one teammate review before merging.
