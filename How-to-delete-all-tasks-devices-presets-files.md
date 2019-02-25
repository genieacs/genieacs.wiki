
Here is something I whipped together that can easily be modified to delete all tasks/devices/presets/files. It requires curl and jq. If you want to change the script to perform the work instead of echoing the command to the console, delete the echo on line 26. If you want to delete all tasks, change ```COLLECTION=devices``` to ```COLLECTION=tasks```

```bash
#!/usr/bin/env bash

SERVER=192.168.7.80
COLLECTION=devices
DATA=`curl http://${SERVER}:7557/${COLLECTION}?projection=_id | jq -r '.[]._id'`

urlencode() {
    # urlencode <string>
    old_lc_collate=$LC_COLLATE
    LC_COLLATE=C

    local length="${#1}"
    for (( i = 0; i < length; i++ )); do
        local c="${1:i:1}"
        case $c in
            [a-zA-Z0-9.~_-]) printf "$c" ;;
            *) printf '%%%02X' "'$c" ;;
        esac
    done

    LC_COLLATE=$old_lc_collate
}

for id in $DATA; do
    i=$( urlencode $id )
    echo curl "http://${SERVER}:7557/${COLLECTION}/${i}"; -X DELETE
done
```