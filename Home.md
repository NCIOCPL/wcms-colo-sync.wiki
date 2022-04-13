The COLO AWS Control script will be run on the same server as the File-copy batch script, using Windows task scheduler

There are three tasks invoked in this order by the control script: aws_refresh.ps1
1.	File-copy batch script, exit code of 0 means success
2.	DB stored procedure, return code of 0 means success
3.	centOS Elasticsearch index restore, output message of "success" means success
 
If any of the tasks returns a code other than the expected success code, the control script will send email and halt.
 
## settings.xml
 
File batchcmd=aws_colo_sync
storedprocedure=master.dbo.usp_Colo_Refresh_Status
 
## Sync Verification Procedures
 
### A) File Copy check

Run the script below to output a list of files that were published to PROD within the last 24 hours and should be included in most recent COLO refresh:

1. Run script on Shady Grove PROD Percussion DB. Note: replace the publishing dates with any date of interest

`select location, min(publishing_date)   from PSX_PUBLICATION_DOC d where location like 'live/%'   group by location having min(publishing_date) between '2018-2-26 03:00:00' and '2018-2-27 21:00:00' order by 1`
 
2. Capture outputted list of cancer.gov locations and dates
 example location: live/publishedcontent/PageInstructions/about-nci/organization/cgh/blog/2018/int-hpv.xml

3. Verify that outputted URLS's exist at COLO by navigating to that URL in AWS COLO 
example check URL: https://colo-aws.cancer.gov/publishedcontent/PageInstructions/about-nci/organization/cgh/blog/2018/int-hpv.xml

4. Visit Production location to verify that COLO content matches Production content:
example Prod URL: https://www.cancer.gov/publishedcontent/PageInstructions/about-nci/organization/cgh/blog/2018/int-hpv.xml
 
### B) DB check at COLO AWS DB server: 
1. Capture outputted list of cancer.gov locations and dates by running below script at COLO AWS DB
 
`select top 10 h.*, b.server_name, b.backup_finish_date`
`from msdb.dbo.restorehistory h inner join msdb.dbo.backupset b on h.backup_set_id = b.backup_set_id`
`where h.destination_database_name = 'percCancergov'`
`order by h.restore_date desc`

2. Note that the PercCancerGov and CDRLiveGK databases should be refreshed daily

3. Note that backup date should be today's date (or 11pm on the preview day) 
 
### C) ES check at COLO AWS ES server:
1. Capture output of COLO AWS search items by running below script at AWS ES Server

`curl -XPOST "http://localhost:9200/cgov/_search/template?pretty" -d'  { "template": { "id": "cgovSearch" }, "params": { "my_value" : "breast cancer","my_size" : 10, "my_from" : 0 ,"my_fields": ["segment"], "my_site": "all"  }    }`

2. Complete a site wide search in the front end of cancer.gov on the term 'breast cancer'

3. Compare number of results from COLO AWS to number of results from cancer.gov sitewide search -- the two counts should be close to one another

4. Verify that the segment column has a recent timestamp 
 
 
 
 
