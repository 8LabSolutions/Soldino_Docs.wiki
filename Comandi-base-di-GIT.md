**$git clone "link_del_report"** il link si prende dalla repository sul github se prendete il link ssh

**$git add "nome_file"** i file vengono messi in una lista che tiene conto dei file da caricare

**$git status** stato dei file locali rispetto repository sul server

**$git commit -m "messaggio"** dice nel messaggio cosa hai modificato e perchè (tipo delle configurazioni)

**$git push origin "nome_del_branch"** serve per caricare i file nella repository remota

**$git branch "nome_del_nuovo_branch" "nome_branch_partenza"** creare nuovi branch

**$git branch -d "nome_del_branch"** cancellare un branch dopo un merge

**$git branch -D "nome_del_branch"** cancellare un branch

**$git checkout "nome_del_branch"** fare switch al branch indicato

**$git rm "nome_del_file"** rimuovere un file

**$git pull origin "nome_del_branch"** scaricare file presenti nella repository remota

**$git merge "nome_del_branch"** per fondere il branch indicato con quello corrente

**$git show** mostra le ultime modifiche

**$git log --pretty=oneline** mostra tutti commit fatti con id

**$git reset --hard "id"** ritorna commit selezionato senza possibilità di tornare a tutti quelli che sono tra quello di partenza a quello in cui si è tornati

_procedura per recuperare un file cancellato/modificato_ di cui si è fatto git add $git status dovrebbe comparire in rosso una scritta che indica il file che è stato cancellato/modificato $git checkout -- "nome del file" ricrea il file com'era al momento dell'add

(Per tale guida si ringraziano i ragazzi di Leaf)