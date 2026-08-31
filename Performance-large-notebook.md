# Zim performance for large notebooks

## Summary
- Indexing cache allows fast opening of a *very* large notebook when the index is up to date, UI opens and is usable in seconds, background index checks takes a minute or so, but should not interfere with using the application
- Indexing speed scales with the amount of text that needs to be read and parsed. Parsing a few hundred megabytes can take a few minutes; parsing gigabytes can take an hour or more -- but I consider a gigabyte of text an unrealistic use case - indexing is still fast compared to the time it will take to type that much text ;) 
- Large text attachments are handled (ignored) correctly by the indexer
- To improve indexing speed, the speeds of parsing the text probably needs improvement; the indexer itself behaves quite OK
- Full content search is slow (compared to tools like `grep`) and slows down the more files are found. Searching index keywords (e.g. tags, links, pagenames) will be fast.

## Test

Generated 3 random notebooks:

1. 16_000+ files over 600+ folders, total size on disk 200Mb (many small files)
2. 16_000+ files over 600+ folders, total size on disk 3Gb (many larger files) 
3. the same as #1 but with a single ".txt" attachment of 1Gb

For each notebook
- index the notebook from scratch and time it
- open the UI and time how quick the UI opens and how long the background check runs

Indexing with "zim --index" takes 3-4 minutes for #1 & #3, but over 60 minutes (!) for #2

Once the indexing is complete I open the notebook with zim. For all 3 cases, the UI responds within seconds. The background index check runs for 1-2 minutes but does not interfere with using the application already.

## Commands needed

To create a test notebook run: `$ python3 ./tools/create_large_test_notebook.py ../test_large_notebook`

To create a test notebook with large file sizes, modify the script and change `content = [...] *10` into `content = [...] *1000`

To create a large attachment run: `$ head /dev/uramdum -c 1G > ../test_large_notebook/attachment.txt`

To verify size on disk: `$ du -h  ../test_large_notebook`

To time indexing: `$ time ./zim.py --index -D ../test_large_notebook/`

To modify the logging and include timestamps to the debug output modify `zim.py` as follows:

  ```
  -       logging.basicConfig(level=level, format='%(levelname)s: %(message)s')
  +       logging.basicConfig(level=level, format='%(levelname)s %(asctime)s %(message)s')
  ```

## Results

ToDo: test with commit 5f08b8b50e729d75af2e1e63b80f1eb7c1b985a7 - 2026-08-31


Tested July 2021, using development branch commit e31471ade81f5ae0032462d38b68d0cd9c1ed39d

- OS: linux Ubuntu
- System: Lenovo laptop ~ 2015 model Intel i5, 64bit, regular HDD

| notebook | files | folders | size | index time | startup time | background check | 
| ---      | ---   | ---     | ---  | ---        | ---          | ---              |
| 1        | 16275 | 651     | 194M | 3m33       | seconds      | ~ 1 minute       |
| 2        | 16275 | 651     | 3,3G | 63m17      | seconds      | ~ 1 minute       |
| 3 (*)    | 16275 | 651     | 1,1G | 3m38       | seconds      | ~ 1 minute       |

*) Notebook content same as #1, but with large ".txt" attachment

## Notes

- When testing a new version (or e.g. switching between master and develop branches) you may need to run an index update first for fare comparison, sometimes an update is needed when the database scheme changed

- The index uses the "mtime" time stamps on files and folders. If your notebook needs index updates every time you open it, and you have a non-standard file system, it might be the file system does not represent mtimes correctly.

- By default the index is in the user cache folder (~/.cache on unix) so using the same notebook from multiple systems may result in indexing the same changes multiple times. You can choose to store the index in the notebook itself (see manual for the "shared" notebook property), however this may cause trouble if you try to access from both systems at the same time.

- Searching could probably be sped up by actually using tools like `grep` to do the searching for us. See ticket [#64](https://github.com/zim-desktop-wiki/zim-desktop-wiki/issues/64)
