- [via](https://askubuntu.com/questions/412844/can-i-view-firefox-history-with-the-terminal#412890)

```sh
cd ~/.mozilla/firefox/w4wcp85s.default/
# run the database:
sqlite3 places.sqlite

# list tables:
.tables
# moz_anno_attributes    moz_favicons           moz_items_annos      
# moz_annos              moz_historyvisits      moz_keywords         
# moz_bookmarks          moz_hosts              moz_places           
# moz_bookmarks_deleted  moz_inputhistory

# show some history:
SELECT * FROM moz_historyvisits LIMIT 1;
# 94|http://forums.linuxmint.com/|Linux Mint Forums • Index page|moc.tnimxunil.smurof.|0|0|0||34||LEbPUqB1YJaH|1|125511536805410||

# list the column names for the places table:
PRAGMA table_info(moz_places);
# 0|id|INTEGER|0||1
# 1|url|LONGVARCHAR|0||0
# 2|title|LONGVARCHAR|0||0
# 3|rev_host|LONGVARCHAR|0||0
# 4|visit_count|INTEGER|0|0|0
# 5|hidden|INTEGER|1|0|0
# 6|typed|INTEGER|1|0|0
# 7|favicon_id|INTEGER|0||0
# 8|frecency|INTEGER|1|-1|0
# 9|last_visit_date|INTEGER|0||0
# 10|guid|TEXT|0||0
# 11|foreign_count|INTEGER|1|0|0
# 12|url_hash|INTEGER|1|0|0
# 13|description|TEXT|0||0
# 14|preview_image_url|TEXT|0||0
```

and so on and so forth, or run it non-interactively in the shell, like:

```sh
sqlite3 places.sqlite "SELECT * FROM moz_places LIMIT 1;"
# 94|http://forums.linuxmint.com/|Linux Mint Forums • Index page|moc.tnimxunil.smurof.|0|0|0||34||LEbPUqB1YJaH|1|125511536805410||
```

## See also

- https://askubuntu.com/questions/412844/can-i-view-firefox-history-with-the-terminal#412890
- non-technical description: https://support.mozilla.org/en-US/kb/profiles-where-firefox-stores-user-data#firefox:linux:fx57
- 

---

# Thoughts

- would be able to script this in Python ([example code](https://github.com/csev/py4e/search?utf8=%E2%9C%93&q=sqlite3&type=) - either as SQL queries or Py equivalents)
- could replace what I was hoping a Chrome extension would be able to do
- could interface with e.g. [web-log](https://github.com/qu-reeds/web-log/wiki/18%E2%A0%B6Jan)
- potentially view time spent on different sites (but may only give on/exit times - but may be enough)
- etc. etc.