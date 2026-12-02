# Laboratory Worksheet 10 Peer-Review Checklist

| # | Review question | Source |
|---|---|---|
| Ex. | Does the function fulfill the requirement it implements? | [README.md](README.md), pull request |
| 1 | Does the change include clear setup or usage documentation? | [README.md](README.md) |
| 2 | Does the change avoid committing secrets or private credentials? | [js/supabase-config.js](js/supabase-config.js) |
| 3 | Does the UI preserve role-based access and validation? | [js/script.js](js/script.js), [supabase/functions/manage-user-roles/index.ts](supabase/functions/manage-user-roles/index.ts) |
| 4 | Are migrations safe and ordered? | [supabase/migrations/](supabase/migrations/) |
| 5 | Are network, offline, validation, and save failures handled clearly? | [js/script.js](js/script.js) |
| 6 | Are names, formatting, structure, comments, and error handling consistent with the guide? | [STYLE_GUIDE.md](STYLE_GUIDE.md) |
