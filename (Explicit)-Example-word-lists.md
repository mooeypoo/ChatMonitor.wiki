This page includes groups of word lists that can serve as initial list for your plugin, responding to basic curse words and bad words with and without regular expression allowances. 

**This page serves to help admins with a preliminary list that blocks most prevalent bad words for their servers.** It includes a lot of bad and terrible words, but the purpose is to be able to give admins a way to block the most common ones. 

The lists are prewritten in yaml-list format so admins can immediately copy/paste those into their ChatMonitor word list config files, as-is. Please note that some entries are surrounded by quotes, when needed, to adhere to yaml specs.

If you have suggestions for corrections or additions, please submit an issue.

= Resources
There are other systems and plugins that strive to filter bad words from software that have similar lists and are used to supplement the bad word list recommendations below.

* `bad-words` [npm package by web-mech](https://github.com/web-mech/badwords). MIT license. [Word list](https://github.com/web-mech/badwords/blob/master/lib/lang.json).

= Notes
The list uses regular expression rules. This means that by default, word entries are considered to trigger any instance where they appear even if they are part of another word. To prevent that, word entries should be wrapped with `\b` regex tag to note a word limit.

Example:
```
# This will trigger 'foo' but also 'food'
- foo
# This will trigger 'foo' and *not* 'food'
- \bfoo\b
```

= Common curse words

```yaml
- ahole
# Cover 'anus' as a word, but not as part of other words
- \banus\b
# Cover 'ass' on its own, never 'assassin' or 'bass', but add specific bad word examples like 'assface'
- \bass\b
- \bassface
- \basshole
- \bassh0le
- \bash0le
- \bashole
```
