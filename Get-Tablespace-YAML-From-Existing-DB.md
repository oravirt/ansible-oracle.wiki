If you want to create an inventory entry from an existing database — especially, when it contains many tablespaces — you can run the following SQL query to get a prepared YAML for the `tablespaces:` part of your config:

```sql
set PAGESIZE 0
set FEEDBACK OFF

select '    - {name: '||f.TABLESPACE_NAME
              ||', size: '||round(sum(bytes)/1024/1024)
              ||'M, autoextend: true, next: 50M, maxsize: '
              || round(sum(case when maxbytes < bytes then bytes else maxbytes end)/1024/1024)
              ||'M, content: '|| max(decode( t.CONTENTS, 'UNDO', 'undo', 'TEMPORARY', 'temp', 'permanent'))
              ||', state: present, bigfile: '
              || max(decode( t.BIGFILE, 'NO', 'false', 'YES', 'true', 'false'))
              ||'}'
              as yaml
       from sys.dba_data_files f, dba_tablespaces t
       where t.tablespace_name = f.tablespace_name
       group by f.tablespace_name
       union all
select '    - {name: '||TABLESPACE_NAME||', size: '||round(sum(bytes)/1024/1024) ||'M, autoextend: true, next: 50M, maxsize: '
              || round(sum(case when maxbytes < bytes then bytes else maxbytes end)/1024/1024)
              ||'M, content: temp, state: present, bigfile: true}'
              as yaml
       from sys.dba_temp_files
       group by tablespace_name
order by 1
;
```

**Note**: This works for non-CDB; if you have specific tablespaces for PDBs, this needs to be adapted.
**Note**: The `autoextend next` size is hard coded for the time being.