## Bruk et Bash-skript hvis du vil automatisere innlasting av flere SQL-filer. < TIL SEINERE!!

Hvis du vil ha dynamisk innlasting av SQL-filer En mer fleksibel løsning er å lage et Bash-skript (reset.sh):

#!/bin/bash
sqlite3 my_database.db <<EOF
DELETE FROM words;
DELETE FROM sentences;
.read schemas/seed_data/words_data.sql
.read schemas/seed_data/sentences_data.sql
EOF

Kjør det med:
`bash reset.sh`