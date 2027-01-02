# Day 1 — Linux Core Commands

- **find:** Searched files with `-type f` and tested `-mtime -2` vs `-mtime +2` (with `touch -d`).
- **grep:** Filtered `ERROR` lines and checked context/matches.
- **awk:** Adjusted column indices when `ERROR` appeared in `$2`; used `NR` (line number) and `NF` (field count / `$NF` last field).
- **sed:** Previewed replacements and line ranges before touching files.
- **tar:** Archived logs into `day1-logs.tar.gz` and inspected with `-tzf`.
- **Error hit & fix:** `awk '$3 == "ERROR"'` returned empty because `ERROR` was in column `$2` in my `app.log`.

# =============================================================================
# 1. SED — Stream Editing, Ranges, Substitutions & In-Place Edits
# =============================================================================

# Core & line ranges
sed 's/WARN/NOTICE/g' app.log
# Replaces every (g) occurrence of WARN with NOTICE on each line; prints to stdout without modifying app.log.

sed -n '2,4p' app.log
# Quiet mode (-n) + print (p) only lines 2 through 4 (inclusive).

sed -n '/db-timeout/,/retry-success/p' app.log
# Prints every line range starting at db-timeout through the next retry-success (repeats if more pairs exist).

sed '1d' app.log
# Deletes (d) line 1 from the output stream (useful for stripping a header).

sed -n '$p' app.log
# Prints only the last ($) line of app.log.

# Line deletion & cleanup
sed '/INFO/d' app.work.log
# Drops every line containing INFO.

sed '/^[[:space:]]*$/d' app.work.log
# Drops empty lines or lines containing only spaces/tabs.

sed '/^[[:space:]]*#/d' config.conf
# Drops comment lines starting with # (including leading whitespace); preserves blank lines.

# Replacements, backreferences & alternate delimiters
sed 's/error/ERR/gI' app.work.log
# Case-insensitive (I, GNU sed) global (g) replacement of error with ERR.

sed -E 's/(host=)[^ ]+/\1<REDACTED>/g' app.work.log
# Extended regex (-E) captures host= as \1 and masks non-space values after it across the line.

echo "prod:db-1" | sed -E 's/^([^:]+):(.*)$/\2 -> \1/'
# Splits on the first : into two groups and flips them to db-1 -> prod.

sed 's|/var/log|/mnt/archive/logs|g' app.work.log
# Uses | as the s delimiter so slashes in paths don't need escaping.

echo "a=1 a=2 a=3" | sed 's/a=/val=/2'
# Replaces only the 2nd match of a= on the line (a=1 val=2 a=3).

# Insert, append, chained edits & backup in-place
sed '1i === LOG REPORT ===' app.work.log
# Inserts (i) a header line before line 1.

sed '$a === END OF REPORT ===' app.work.log
# Appends (a) a footer line after the last ($) line.

sed -e 's/WARN/NOTICE/g' -e '/^$/d' app.work.log
# Chains two sed scripts in one pass: renames WARN -> NOTICE and deletes blank lines.

sed -i.bak 's/status=504/status=504(timeout)/g' app.work.log
# Edits app.work.log in place while saving the original as app.work.log.bak.

# Validated forms of the /NOTICE/WARN/p check
sed -n '/NOTICE/,/WARN/p' old.log
# Prints line ranges from NOTICE through WARN (inclusive).

sed -n 's/NOTICE/WARN/gp' old.log
# Substitutes NOTICE -> WARN globally on matching lines and prints only modified lines (-n + p).

sed -En '/NOTICE|WARN/p' old.log
# Prints individual lines containing either NOTICE or WARN (no lines in between).

# =============================================================================
# 2. TAR — Archiving, Listing, Extracting & Appending
# =============================================================================

tar -czf day1-logs.tar.gz app.log nested/
# Creates (c) a gzipped (z) archive (f) containing app.log and nested/.

tar -tzf day1-logs.tar.gz
# Lists (t) the contents of the gzipped archive without extracting.

tar -czf clean-logs.tar.gz --exclude='*.bak' --exclude='nested' .
# Packs . into a gzipped archive while skipping *.bak files and the nested directory.

mkdir -p /tmp/restore && tar -xzf day1-logs.tar.gz -C /tmp/restore
# Ensures /tmp/restore exists, then extracts (x) the archive into it (-C).

tar -xzf day1-logs.tar.gz app.log
# Extracts only app.log from the archive into the current directory.

tar -cf bundle.tar app.log && tar -rf bundle.tar nested/logs/old.log
# Creates an uncompressed .tar, then appends (-r) nested/logs/old.log to it.

tar -tzf day1-logs.tar.gz >/dev/null && echo "Archive OK"
# Validates archive readability/integrity by discarding the listing and printing Archive OK on exit 0.

# =============================================================================
# 3. GREP + AWK — Filtering, Field Extraction & Aggregations
# =============================================================================

grep "ERROR" app.log | awk '{print $1, $4, $5}'
# Filters ERROR lines, then prints columns 1, 4, and 5.

grep "ERROR" app.log | awk '{print $4}' | sort | uniq -c | sort -nr
# Counts occurrences of column 4 on ERROR lines and sorts highest-count first.

awk 'NR==1 {for (i=1; i<=NF; i++) print i, $i}' app.log
# On line 1, prints each field index and value (1..NF) to help map columns.

awk '$2 == "ERROR" {print $1, $3, $4}' app.log
# Exact field match: prints columns 1, 3, and 4 when field 2 is ERROR.

awk -F'=' '/duration/ {print $2}' app.log
# Uses = as the field separator and prints field 2 for lines containing duration.

awk -F'duration=' '/duration=/ {split($2, a, "ms"); sum += a[1]; n++} END {print "avg_ms=" sum/n}' app.log
# Extracts numeric ms durations after duration=, sums them, counts matches, and prints the average in END.

awk '{count[$2]++} END {for (k in count) print k, count[k]}' app.log
# Frequency histogram of field 2 (e.g., log levels) across the file.

awk '$1 == "2027-01-02" && $2 == "ERROR" {printf "%s -> %s\n", $1, $3}' app.log
# Filters by date + ERROR and formats output with printf.

awk '!seen[$4]++' app.log
# Deduplicates lines in order of first appearance based on column 4.

awk '{print $NF}' app.log
# Prints the last field of every line.

awk '$2 == "ERROR" {print NR, $0}' app.log
# Prints the line number (NR) and full line for ERROR records.

awk '{print "line " NR " has " NF " fields"}' app.log
# Reports the record number and field count for every line.

awk 'tolower($0) ~ /error/ {print NR, $0}' app.log
# Case-insensitive regex match for error anywhere on the line, prefixed with NR.

awk '$0 ~ /\<ERROR\>/ {print $1, $0}' app.log
# Word-boundary match (\<...\>, GNU awk) for ERROR, printing column 1 and the full line.
