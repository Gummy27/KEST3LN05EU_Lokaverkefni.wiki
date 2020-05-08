# The backup script
[home-backup.sh](https://github.com/Gummy27/KEST3LN05EU_Lokaverkefni/blob/master/home-backup.sh)

![altImage](https://github.com/Gummy27/KEST3LN05EU_Lokaverkefni/blob/master/home-backup-test.PNG)

***

# Setja upp vikulegt backup

Ég notaði crontab til að framkvæma skriftuna. Línan sem að ég skrifaði svo crontab keyrði þetta á miðnæti hvers sunnudags er: 

_0 0 * * FRI /home/mummsi/Documents/scripts/home-backup.sh_
