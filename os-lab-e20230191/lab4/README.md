# OS Lab 4: Linux I/O Redirection and Pipelines

Name: Nhel Sokunthika
Student ID: e20230191
Status word: sent
Other word: clear

## 1. Prediction (made before running commands)

- First selected quantity: 7
- Matching-record count: 3
- Error stream: 3

Observed: first quantity 8, count 3, no error output.
What I got wrong or right: count 3

## 2. Guided: streams, append and tee

- Which operator preserved the first observation? >> appends to the file, so "first observation" stayed. A single > would have replaced the file.
- Which command displayed output while saving it? tee. It prints to the screen and writes the same output to a file (tee -a appends instead of replacing).
- What did demo-out.txt and demo-error.txt show? demo-out.txt was empty because cat failed and produced no normal output. demo-error.txt held the error message saying data/not-present.csv does not exist. echo $? printed a nonzero status.

## 3. Core 1: select, extract, count

Commands used (also saved in evidence/commands.txt):

grep '^sent,' data/events.csv | tee evidence/selected.txt
grep '^sent,' data/events.csv | cut -d, -f2 | tee evidence/fields.txt
grep '^sent,' data/events.csv | wc -l > evidence/normal.txt

Result: 3 matching rows, 3 quantities, count = 3. diff printed nothing, so the count matches expected.txt. The look-alike sent-late row was not selected.

What changed between stages: The first command only selects whole rows whose first field is exactly sent (the comma in the pattern excludes sent-late). The second adds cut -d, -f2, which keeps only the count field of each selected row. The third replaces cut with wc -l, which counts the selected lines, so the output becomes one number (the record count) instead of the rows or their quantities.

## 4. Core 2: changed inputs and missing files

grep '^sent,' data/no-match.csv | wc -l > evidence/edge.txt
grep '^sent,' data/changed.csv | wc -l >> evidence/edge.txt
cat data/missing.csv > evidence/stdout.txt 2> evidence/stderr.txt
echo $? > evidence/status.txt

Results: edge.txt = 0 then 4. stdout.txt is empty, stderr.txt names missing.csv, and status.txt is nonzero.

Which test catches which mistake:
- Prefix matching: the changed.csv test. It adds a sent-late,99 row. If the pattern were ^sent without the comma, that row would be selected too and the count would be 5 instead of 4.
- Counting quantities instead of records: the sent,7 row in changed.csv. A correct record count goes up by 1 (to 4). Adding quantities would jump by 7.
- Discarding earlier results with >: edge.txt. The second command uses >>. With > it would overwrite the 0 from the no-match test and the file would show only the last count.

## 5. Plus: no-match status

grep '^sent,' data/no-match.csv printed nothing and echo $? gave 1.

Difference from a missing file: Exit status 1 from grep means it ran correctly and found no matching line. That is a normal result, not an error. A missing file is a real error: cat prints a diagnostic on stderr, produces no stdout, and exits with a nonzero status. "No matching record" must not be reported as "file missing".

## 6. Challenge: display and save both streams

cat data/events.csv data/missing.csv 2>&1 | tee evidence/challenge.txt

Why `cat ... | tee ...` alone doesn't save the diagnostic: A pipe carries only stdout. Without 2>&1, the error message from the missing file goes to stderr, so it appears on the screen but never reaches tee, and it isn't saved. Putting 2>&1 before the pipe redirects stderr into stdout, so the diagnostic travels through the pipe and tee saves it too.

## 7. Live checkpoint

## Not yet finish checkpoint
- Commands used: 
- Selected rows saved in evidence/checkpoint-selected.txt
- Count saved in checkpoint.txt: 

## 8. Disbrief
Sokunthika: - What each pipeline stage receives and produces: grep reads the file (or stdin) and outputs only the matching lines. cut receives those lines and outputs just the chosen field. wc -l receives lines and outputs one number, the line count.
- Why wc -l is not a sum: it counts lines (records), not the values inside them. A row with quantity 7 is still one line, so it adds 1 to the count.
- How I proved the missing-file message used stderr: I redirected the streams to separate files. The message appeared in stderr.txt while stdout.txt stayed empty.
- Why a pipeline can print 0 and still have an input failure: a pipeline normally reports the exit status of its last command. In cat data/missing.csv | wc -l, cat fails but wc succeeds and prints 0, so the status is 0 even though the input was never read.
