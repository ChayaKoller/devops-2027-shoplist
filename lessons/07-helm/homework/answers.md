**2, release ו-revision?**
chart הוא התבנית: תיקייה עם templates ו-values. release הוא התקנה אחת של chart, עם שם, ב-namespace. revision הוא גרסה של release: כל install, upgrade או rollback יוצר revision חדש.

**3. איך דורסים ערכים, ומה סדר העדיפויות?**
`values.yaml` של ה-chart הוא ברירת המחדל. קבצים עם `-f` דורסים אותו, לפי הסדר בשורה. `--set` דורס את כולם. ב-upgrade, כל ערך שלא הועבר שוב חוזר לברירת המחדל, אלא אם משתמשים ב-`--reuse-values`.

**4. מה קורה ב-`helm rollback`, ולמה נוצר revision חדש?**
Helm לוקח את ה-manifests של ה-revision הישן ומחיל אותם שוב. ההיסטוריה לא נמחקת: ה-rollback הוא revision חדש, עם תוכן זהה לישן. כך רואים מה קרה ומתי.

**5. מה קורה ל-PVC ב-`helm uninstall`?**
אם ה-PVC הוא חלק מה-chart, הוא נמחק יחד עם כל השאר, וגם הנתונים. כדי לשמור אותו, מוסיפים לו annotation: `helm.sh/resource-policy: keep`. בעבודה אמיתית, מסד נתונים חשוב בדרך כלל לא נמצא בכלל באותו chart.

**6. איפה Helm שומר את ההיסטוריה?**
בתוך ה-cluster, כ-Secrets באותו namespace של ה-release, בשם כמו `sh.helm.release.v1.<name>.v<revision>`. אין שרת נפרד.

**7. מה ההבדל בין requests ל-limits?**
requests הוא המינימום המובטח: ה-scheduler מציב pod רק ב-node שיש בו מספיק מקום לפי ה-requests. limits הוא התקרה: על CPU מעל התקרה, ה-container מואט. על זיכרון מעל התקרה, הוא נהרג (`OOMKilled`) ומופעל מחדש. ו-HPA מחשב אחוזים מתוך ה-requests.

**8. מה ההבדל בין Deployment, Job ו-CronJob?**
Deployment מחזיק pods שרצים תמיד, ומקים אותם מחדש אם הם נגמרים. Job מריץ משימה עד שהיא מסתיימת בהצלחה, ומנסה שוב אם נכשלה. CronJob יוצר Job לפי לוח זמנים, כמו cron ב-Linux. דוגמה: גיבוי לילי.

**9. מתי StatefulSet ולא Deployment?**
כשכל pod צריך זהות קבועה: שם קבוע (`postgres-0`), ארונית משלו (`volumeClaimTemplates`), ועלייה לפי הסדר. מתאים למסדי נתונים ולמערכות מבוזרות כמו Kafka. לאפליקציות בלי מצב, כמו backend, Deployment עדיף.

**10. איך HPA מחליט כמה pods צריך?**
הוא קורא מדדים מ-`metrics-server`, משווה את הממוצע ליעד (למשל 70% מה-requests של CPU), ומשנה את `replicas` של ה-Deployment, בין המינימום למקסימום. הוא מגדיל מהר, ומקטין לאט, כדי לא לקפוץ הלוך וחזור.
