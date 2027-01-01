# zbash — ZerOS'un Bash uyumlu betik kabuğu

`zbash`, ZerOS'a gömülü, süreç gerektirmeyen Bash alt kümesi yorumlayıcısıdır. Bu depo `kernel/zbash/` kaynaklarının ayrı kopyasıdır (v0.1.0-alpha, commit `cec6713`).

## İçerik
- `kernel/zbash/` — ayrıştırıcı, genişletme, yürütücü, yerleşikler ve yardımcı komutlar
- `docs/BASH.md` — desteklenen dil kapsamı ve bilinçli sınırlar
- `scripts/test-bash.sh` — QEMU seri konsol uçtan uca testi

## Kapsam
Değişkenler, tırnak/genişletme, aritmetik `$(( ))`, komut ikamesi `$( )`, kontrol akışı, fonksiyonlar, `local`, borular, yönlendirmeler, here-string/heredoc, glob, `set -e`/`-u`/`pipefail`, RAM+VFS dosya katmanı, `cat`/`ls`/`wc`/`tr`/`grep`/`head`/`tail`/`sort`/`uniq`, etkileşimli satır düzenleyici ve sekme tamamlama.

## Derleme ve test
Tam derleme ve QEMU testi ana `zerOS` deposunda yapılır (`make test`). Bu ayrı depo, zbash kaynağının GitHub'da bağımsız repo olarak durması içindir.
