**This page serves to help admins with a preliminary list that blocks most prevalent bad words for their servers.** It includes a lot of bad and terrible words, but the purpose is to be able to give admins a way to block the most common ones. 

The lists are prewritten in yaml-list format so admins can immediately copy/paste those into their ChatMonitor word list config files, as-is. Please note that some entries are surrounded by quotes, when needed, to adhere to yaml specs.

If you have suggestions for corrections or additions, [please submit an issue](https://github.com/mooeypoo/ChatMonitor/issues/new?template=additions-edits-for-the-default-curse-word-entries.md&title=%5BWord+list%5D+).

# Resource

There are other systems and plugins that strive to filter bad words from software that have similar lists and are used to supplement the bad word list recommendations below.

* `bad-words` [npm package by web-mech](https://github.com/web-mech/badwords). MIT license. [Word list](https://github.com/web-mech/badwords/blob/master/lib/lang.json).

# Notes
The list uses regular expression rules. This means that by default, word entries are considered to trigger any instance where they appear even if they are part of another word. To prevent that, word entries should be wrapped with `\b` regex tag to note a word limit.

Example:
```
# This will trigger 'foo' but also 'food'
- foo
# This will trigger 'foo' and *not* 'food'
- \bfoo\b
```

# Common curse words

```yaml
# Cover 'ahole*'
- \baholes?\b
- \basshats?\b
- \bassh[0o]les?\b
# Cover 'anus' as a word, but not as part of other words
- \banus\b
# Cover 'ass' on its own, never 'assassin' or 'bass', but add specific bad word examples like 'assface'
- \bass\b
- \bass\s*\S?\s*face
- \bass?\s*\S?\s*h[o0]le
- \bass\s*\S?\s*w[1!i]pex
- \bazzh[o0]le
- \bbast[ae]rd
# Iterations of "bitch"
- \bb[1!i]a?tch
# Cover the combination of both words with any separator, or no separator
- \bblow\s*\S?\s*job\b
- \bbutthole\b
- \bbuttwipe\b
- c0ck
- c0k
# Cover the combination of both words with any separator, or no separator
- \bcarpet\s*\S?\s*muncher\b
- \bclit\b
- \bcocks?\b
- \bcock\s*\S?\s*head\b
- \bcock\s*\S?\s*sucker\b
- \bcrap\b
- \bcum\b
# Cover anything that starts with the word
- \bcunt
# Cover the word itself (not as part of other words) but add specific examples after
- \bdick\b
- \bdick\s*\S?\s*head\b
# Cover 'dildo' / 'dilldo' / 'dildos' and its 'dild0' alternative
- \bdill?dos?\b
- \bdill?d0s?\b
- \bdyke\b
# Match the word "fuck" as is (inside anything) or with spaces, dots, underlines or dashes between the letters
- f[\._\-\s]*u[\._\-\s]*c[\._\-\s]*k
# Match standalone word iterations of 'fag'. This is very inclusive and may produce false-positives
# this includes 'fag1t', fag0t, etc
- \bfagg?(ie)?([oei01]t)?y?[sz]?\b
# Common iterations on "fuck" (fuk/fukah/fukkin) - as individual words
- \bfukk?(ing?|ah?)?\b
# Match "jackoff"/"jerkoff" with or without spaces between the words
- \bjack\s*\S?\s*off\b
- \bjerk\s*\S?\s*off\b
- \bjerk\s*\S?\s*face\b
- \bkunts?\b
- \blezzian\b
- \d[i1]psh[i1]ts?\b
- \bmass?t[ue]rbai?t(e|[i1]ng|er)\b
- \bn[1!i]gg?(er|a|ah|ur)\b
- \borgas[iu]?m\b
- \bpe+n[1iua]s+\b
# This is fairly inclusive; would also fit things like "pinus" and "penus" and "pin1s"
- \bp[ei]+n[1iu]+s+\b
# Ph-prefix iterations of 'fuck'
- \bphuck(er|[1!i]ng)?\b
- \bphukk?(er|[1!i]ng)\b
- \bpuss(y|ee?)\b
- \bretard(ed)?\b
- \bscank\b
- \bsc?hlong\b
- \bsemen\b
- \bsex(y|ing)?\b,
# Iterations on 'shit'
- \bsh[i1!]tt?(er|y|[!1i]ng|z|s)\b
- \bsh[i1!]t[\._\-\s]*face\b
- \bskank(s|e?y)?\b
- \bslutt?(s|z|y)?\b
- \bt[1!i]ts?\b
- \bturds?\b
# Iterations and misspellings of vagina
- \bva[gj][1!i]+na\b
- \bvulva\b
# Iterations and misspellings of whore
- \bwh[o0]+r(e*|3|[1!i]ng)?\b
# Versions of xxx and x-rated
- \bxxx\b
- \bx\s*\S?\s*rated\b
- \bcl[1i!]+t\b

```

