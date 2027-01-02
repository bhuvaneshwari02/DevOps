# Day 1 — Linux Core Commands

- **find:** Searched files with `-type f` and tested `-mtime -2` vs `-mtime +2` (with `touch -d`).
- **grep:** Filtered `ERROR` lines and checked context/matches.
- **awk:** Adjusted column indices when `ERROR` appeared in `$2`; used `NR` (line number) and `NF` (field count / `$NF` last field).
- **sed:** Previewed replacements and line ranges before touching files.
- **tar:** Archived logs into `day1-logs.tar.gz` and inspected with `-tzf`.
- **Error hit & fix:** `awk '$3 == "ERROR"'` returned empty because `ERROR` was in column `$2` in my `app.log`.

# Core & line ranges
sed 's/WARN/NOTICE/g' app.log
sed -n '2,4p' app.log
sed -n '/db-timeout/,/retry-success/p' app.log
sed '1d' app.log
sed -n '$p' app.log

# Line deletion & cleanup
sed '/INFO/d' app.work.log
sed '/^[[:space:]]*$/d' app.work.log
sed '/^[[:space:]]*#/d' config.conf

# Replacements, backreferences & alternate delimiters
sed 's/error/ERR/gI' app.work.log
sed -E 's/(host=)[^ ]+/\1<REDACTED>/g' app.work.log
echo "prod:db-1" | sed -E 's/^([^:]+):(.*)$/\2 -> \1/'
sed 's|/var/log|/mnt/archive/logs|g' app.work.log
echo "a=1 a=2 a=3" | sed 's/a=/val=/2'

# Insert, append, chained edits & backup in-place
sed '1i === LOG REPORT ===' app.work.log
sed '$a === END OF REPORT ===' app.work.log
sed -e 's/WARN/NOTICE/g' -e '/^$/d' app.work.log
sed -i.bak 's/status=504/status=504(timeout)/g' app.work.log

# Validated forms of the /NOTICE/WARN/p check
sed -n '/NOTICE/,/WARN/p' old.log
sed -n 's/NOTICE/WARN/gp' old.log
sed -En '/NOTICE|WARN/p' old.log

tar -czf day1-logs.tar.gz app.log nested/
tar -tzf day1-logs.tar.gz
tar -czf clean-logs.tar.gz --exclude='*.bak' --exclude='nested' .
mkdir -p /tmp/restore && tar -xzf day1-logs.tar.gz -C /tmp/restore
tar -xzf day1-logs.tar.gz app.log
tar -cf bundle.tar app.log && tar -rf bundle.tar nested/logs/old.log
tar -tzf day1-logs.tar.gz >/dev/null && echo "Archive OK"
grep "ERROR" app.log | awk '{print $1, $4, $5}'
grep "ERROR" app.log | awk '{print $4}' | sort | uniq -c | sort -nr

awk 'NR==1 {for (i=1; i<=NF; i++) print i, $i}' app.log
awk '$2 == "ERROR" {print $1, $3, $4}' app.log
awk -F'=' '/duration/ {print $2}' app.log
awk -F'duration=' '/duration=/ {split($2, a, "ms"); sum += a[1]; n++} END {print "avg_ms=" sum/n}' app.log
awk '{count[$2]++} END {for (k in count) print k, count[k]}' app.log
awk '$1 == "2027-01-02" && $2 == "ERROR" {printf "%s -> %s\n", $1, $3}' app.log
awk '!seen[$4]++' app.log
awk '{print $NF}' app.log
awk '$2 == "ERROR" {print NR, $0}' app.log
awk '{print "line " NR " has " NF " fields"}' app.log
awk 'tolower($0) ~ /error/ {print NR, $0}' app.log
awk '$0 ~ /\<ERROR\>/ {print $1, $0}' app.log

