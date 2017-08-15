# What do we want to do?

We have sensors in the field - in Trondheim, Prague and Torino. Every of them is used for different offerings:
 * Trondheim: Offerings høydegradient and lemenplott
 * Prague: Only offering lemenplott
 * Torino: Only offering templogstasjoner

We have our server with address `http://ninistsos01.nina.no/istsos/` which we can modify from address [http://ninistsos01.nina.no/istsos/admin/](http://ninistsos01.nina.no/istsos/admin/). We have received our data (see them in **the demo folder**) and now we would like to upload them on our istSOS server to work with them. 

----------

# Workflow

## Server preparation

## Data upload

------------------

**TODO: Drop the rest**

I want to upload ids and temperatures to the server `localhost/istsos/`, on
service `myservice` and offering `temporary`. 

### My sample data

Repository cloned in `/home/user/workspace/`

Data are saved here: `/home/user/Documents/myprocedure_20172807175100.csv`

| timestamp                        | id | garbage | urn:ogc:def:parameter:x-istsos:1.0:meteo:air:temperature |
|----------------------------------|----|---------|:--------------------------------------------------------:|
| 2017-28-07T15:51:00.000000+01:00 | 1  | fox     |                           24.5                           |
| 2017-28-07T16:51:00.000000+01:00 | 2  | moose   |                            25                            |
| 2017-28-07T17:51:00.000000+01:00 | 3  | manatee |                           3.14                           |

### Import

#### Using shell script

```
cd /home/user/workspace/istSOS-support/
bash import2istsos.sh file_path=/home/user/Documents/myprocedure_20172807175100.csv observation_columns=id,urn:ogc:def:parameter:x-istsos:1.0:meteo:air:temperature timestamp_column=timestamp timestamp_format=YYYY-MM-DDTHH:MM:SS.SSSSSS+HH:MM url=http://localhost/istsos service=myservice offering=temporary procedure=myprocedure
```

Output: 
```
creating .dat from your file
done

uploading your .dat file on the server
Offering: temporary
Procedure: myprocedure
myprocedure > Sensor Description successfully loaded
myprocedure > GetObservation requested successfully executed
Searching: /home/user/Documents/myprocedure_[0-9]*.dat
Before insert ST: myprocedure
 > Begin: 2010-01-01T00:00:00+01:00
   + End: 2017-31-12T23:59:59+01:00
Insert ST: myprocedure
 > Begin: 2017-28-07T15:51:00+01:00
   + End: 2017-28-07T17:51:00+01:00
 > Values: 3
 > Insert observation success: True
```

> **TIP:** You can also use `-d` flag, parameter `file_extension=csv` and
`file_path=/home/user/Documents/myprocedure` to parse all `.csv` files
beginning at `myprocedure` in the `Documents` folder.

#### Using python scripts

```
python /home/user/workspace/istSOS-support/convert2dat.py -path=/home/user/Documents/myprocedure_20172807175100.csv -observation_columns=id,urn:ogc:def:parameter:x-istsos:1.0:meteo:air:temperature -timestamp_column=timestamp -timestamp_format=YYYY-MM-DDTHH:MM:SS.SSSSSS+HH:MM
cd /usr/share/istsos/
python scripts/csv2istsos.py -u http://localhost/istsos -s myservice -o temporary -p myprocedure -w /home/user/Documents/ -m 1000
```

Output: 
```
Offering: temporary
Procedure: myprocedure
myprocedure > Sensor Description successfully loaded
myprocedure > GetObservation requested successfully executed
Searching: /home/user/Documents/myprocedure_[0-9]*.dat
Before insert ST: myprocedure
 > Begin: 2010-01-01T00:00:00+01:00
   + End: 2017-31-12T23:59:59+01:00
Insert ST: myprocedure
 > Begin: 2017-28-07T15:51:00+01:00
   + End: 2017-28-07T17:51:00+01:00
 > Values: 3
 > Insert observation success: True
```

> **TIP:** You can also use `-d` flag, parameter `-file_extension=csv` and
`-path=/home/user/Documents/myprocedure` in `convert2dat.py` to parse all
`.csv`files beginning at `myprocedure` in the `Documents` folder.