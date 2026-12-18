# learn-GitHub

ריפו לתרגול עבודה עם branches.

| Branch | מה זה | לינק |
|---|---|---|
| `main` | גרסת production, הלינק שמשתמשים מקבלים | https://roeyjo57-debug.github.io/learn-GitHub/ |
| `dev` | גרסת עבודה, לינק שרק אני מכיר | (לא כתוב כאן בכוונה) |

## איך עובדים
1. עובדים על `dev` ודוחפים (push). אחרי כדקה הלינק הסודי מתעדכן.
2. כשהגרסה טובה, פותחים Pull Request מ-`dev` ל-`main` וממזגים. אחרי כדקה ה-production מתעדכן.

קבצי האתר נמצאים בתיקייה `site/`. הפרסום נעשה ע"י `.github/workflows/publish.yml`.
