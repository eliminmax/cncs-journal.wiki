# Password Guessing - Tools and techniques



## CeWL

The Custom Word List generator can be used to generate wordlists based on the contents of target websites. It parses a webpage and any pages it links to, up to a given depth.



Example usage from [Kali docs](https://www.kali.org/tools/cewl/)
```bash
cewl -d 2 -m 5 -w docswords.txt https://example.com
```

Breakdown of example:
* `-d 2`: spider to a maximum depth of 2
* `-m 5`: minimum word length of 5
* `-w docswords.txt`: write wordlist generated to docswords.txt
* `https://example.com`: start spidering from this url


## RSMangler

Mangle a given wordlist to create a much longer one

Specify input file with `-f`, output file with `-o`, minimum password size with `-x`, and maximum password size with `-m`. Other options disable specific mangling techniques - list them with `--help` or `-h`.


## Hydra

Given a wordlist and a target, this tool will attempt all passwords in the wordlist.

```sh
# try to access admin@192.0.2.5 over ssh using passwords in wordlist, with up to 4 parallel tasks
hydra -l admin -P wordlist -s 22 -f 192.0.2.5 ssh -t 4
# try to access http://192.0.2.5:8080/admin/ protected by http basic authentication using the username user and passwords in wordlist
hydra -l user -P wordlist -s 8080 -f 192.0.2.5 http-get /admin/
```
