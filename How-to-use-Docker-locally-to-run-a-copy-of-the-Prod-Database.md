* First go to the root folder of your `cord-api-v3` project in the terminal
* Next make sure you have a sibling file in `cord-api-v3` at the root level called "docker-compose.override.yml" with the following contents:
    ```yaml
 	version: '3.7'
 	services:
 	  db:
        # Mount and persist database data
 	    volumes:
 	      - ./data:/var/lib/neo4j/data
    ```
* Start the db using `docker-compose up db`; if this works then you have a working container (otherwise troubleshoot)
* Stop the db using `docker-compose down`. You can open a second terminal to do this or press `control + c` in the current terminal and then run the command
* Copy an old version of the db down from AWS by running the script below (copy and paste in your terminal) ; make sure you replace the two instances of {ask_for_path} below with the real path after asking another dev for it
    ```bash
 	dumps=./data/dumps
 	latestBackupPath=$(aws s3 ls s3://{ask_for_path}/ --recursive | sort | tail -n 1 | awk '{ print $4 }')
 	
 	backupFile=$(basename $latestBackupPath)
 	aws s3 cp s3://{ask_for_path}/$latestBackupPath $dumps/$backupFile
   ```
* Run `tar -xf $dumps/*.tar.gz -C $dumps` to unzip the file and expose the `.backup` file needed.
* Open your /data/dumps directory in your file explorer to find your `.backup` file. It should look something like this: `neo4j-0000-00-00T00-00-00.backup`
* Run "dco run db /bin/bash". Once executed it should start a NEO4J shell
* Run the following script to extract the copied db and restore it within your docker db instance; make sure to replace {filename} below with the actual filename from your /data/dumps directory:

  ```bash
     bin/neo4j-admin database restore --overwrite-destination=true --from-path=./data/dumps/{filename}.backup neo4j
  ```

* Note this last step could take up to 30 minutes or so depending on your local environment

* After this completes you can type `exit` to leave the neo4j shell
* run `rm -rf $dumps/*` to remove the copy from your `/data/dumps` directory.

* Now you can fire up the database within your Docker container:

```
docker-compose up db
```

* At this point you should be able to start `cord-api-v3` and then `cord-field` successfully, and log into your localhost as admin