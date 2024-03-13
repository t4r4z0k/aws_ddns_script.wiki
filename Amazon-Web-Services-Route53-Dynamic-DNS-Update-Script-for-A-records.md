This is a bash script that checks if the IP address set in the A record of a domain is the correct one and automatically updates the A record if needed. Developed and tested on Debian stretch/buster.

Prerequisites:
1. aws cli command line utility installed and configured for all users who will run it
2. aws user account with the following permissions: route53:ListResourceRecordSets, route53:ChangeResourceRecordSets, route53:GetChange
3. config file parameters appropriately updated
4. aws_ddns_aws_ddns_update.sh has to be executable [sudo chmod +x aws_ddns_aws_ddns_update.sh]

Once the setup is done, just execute ./aws_ddns_aws_ddns_update.sh 
All the files used / produced by the script need to be in the same directory as the script (config, aws_ddns_raw_request.json / the log file and the update.json file will be created as appropriate)
