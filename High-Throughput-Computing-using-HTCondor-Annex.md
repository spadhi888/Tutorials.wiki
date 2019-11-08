These tutorials will show how to create a HTCondor based Computing Cluster that elastically expand to Amazon Web Services (AWS) for batch processing. Details of HTCondor can be found [here](http://research.cs.wisc.edu/htcondor/manual/v8.7/index.html). See also [HTCondor Quick Start Guide](https://research.cs.wisc.edu/htcondor/manual/quickstart.html)

# Objectives

* Tutorial I: Launch an on-prem HTCondor cluster to bring resources from Amazon EC2 instances.
  * Submit jobs that are queued by the HTCondor scheduler (schedd) and executed on the worker nodes in Amazon EC2
  * Integrate AWS Monitoring, Logging and other services to the HTCondor Cluster

* Tutorial II: Launch a HTCondor cluster on AWS to bring resources from on-prem as well as Amazon EC2 instances.

Before using HTCondor bursting methods (condor_annex) to use AWS for the first time, we'll have to do three things:

  * Install a personal Condor
  * Prepare your AWS account
  * Configure condor_annex 

## Install a Personal Condor

We recommend that you install a personal condor to make use of condor_annex; it's simpler to configure.

These instructions assume you can create a directory named condor-8.7.9 in your home directory; adjust accordingly if you want to install HTCondor somewhere else. If HTCondor is already installed, you can skip this step.

Download 8.7.9 release from the "tarballs" section that matches your Linux version from [here](https://research.cs.wisc.edu/htcondor/downloads/). If you don't know your Linux version, ask your system administrator. For example: Ubuntu 16.04.5, we use condor-8.7.9-x86_64_Ubuntu16-stripped.tar.gz; Red Hat 7, we use condor-8.7.9-x86_64_RedHat7-stripped.tar.gz, etc.

<div class="highlighter-rouge"><pre class="highlight"><code>
$ mkdir ~/condor-8.7.9; cd ~/condor-8.7.9; mkdir local
$ tar -z -x -f ~/condor-8.7.9-*-stripped.tar.gz
$ ./condor-8.7.9-*-stripped/condor_install --local-dir `pwd`/local --make-personal-condor
$ . ./condor.sh
</code></pre></div>

### Configure public interface

The default personal Condor uses the "loopback" interface, which means it won't talk to anyone other than itself. For condor_annex to work, the personal condor needs to use the Linux machine's public interface. In most cases, that's as simple as adding the following lines to ~/condor-8.7.9/local/condor_config.local. 

<div class="highlighter-rouge"><pre class="highlight"><code>
$ cat   ~/condor-8.7.9/local/condor_config.local

NETWORK_INTERFACE = *
CONDOR_HOST = $(FULL_HOSTNAME)
`# CONDOR_HOST = ec2-35-169-107-32.compute-1.amazonaws.com`
`# CONDOR_HOST should be the public host name of your machine`
</code></pre></div>

Start HTCondor to force the changes to take effect: 
<div class="highlighter-rouge"><pre class="highlight"><code>
$ condor_master
</code></pre></div>

### Test the HTCondor setup
<div class="highlighter-rouge"><pre class="highlight"><code>
$ condor_q


-- Schedd: ip-172-31-66-71.ec2.internal : <172.31.66.71:9618?... @ 10/17/18 18:42:59
OWNER BATCH_NAME      SUBMITTED   DONE   RUN    IDLE   HOLD  TOTAL JOB_IDS

Total for query: 0 jobs; 0 completed, 0 removed, 0 idle, 0 running, 0 held, 0 suspended 
Total for all users: 0 jobs; 0 completed, 0 removed, 0 idle, 0 running, 0 held, 0 suspended

$ condor_status
Name                               OpSys      Arch   State     Activity LoadAv Mem   ActvtyTime

slot1@ip-172-31-66-71.ec2.internal LINUX      X86_64 Unclaimed Idle      0.000 3763  0+00:00:03
slot2@ip-172-31-66-71.ec2.internal LINUX      X86_64 Unclaimed Idle      0.000 3763  0+00:00:03

               Total Owner Claimed Unclaimed Matched Preempting Backfill  Drain

  X86_64/LINUX     2     0       0         2       0          0        0      0

         Total     2     0       0         2       0          0        0      0

$ condor_status -any
MyType             TargetType         Name                                                                                     
                                         
Collector          None               Personal Condor at ec2-35-169-107-32.comp                                                
Scheduler          None               ip-172-31-66-71.ec2.internal                                                             
DaemonMaster       None               ip-172-31-66-71.ec2.internal                                                             
Negotiator         None               ip-172-31-66-71.ec2.internal                                                             
Machine            Job                slot1@ip-172-31-66-71.ec2.internal                                                       
Machine            Job                slot2@ip-172-31-66-71.ec2.internal               

</code></pre></div>

We should also try to submit a job; create the following file 

<div class="highlighter-rouge"><pre class="highlight"><code>
$ cat sleep.submit

executable = /bin/sleep
arguments = 500
+MayUseAWS = TRUE

queue

$ condor_submit sleep.submit
Submitting job(s).
1 job(s) submitted to cluster 1.

$ condor_reschedule
$ condor_q


-- Schedd: ip-172-31-19-204.ec2.internal : <127.0.0.1:59748?... @ 10/16/18 02:07:54
OWNER  BATCH_NAME    SUBMITTED   DONE   RUN    IDLE  TOTAL JOB_IDS
spadhi ID: 1       10/16 02:07      _      1      _      1 1.0

Total for query: 1 jobs; 0 completed, 0 removed, 0 idle, 1 running, 0 held, 0 suspended 
Total for all users: 1 jobs; 0 completed, 0 removed, 0 idle, 1 running, 0 held, 0 suspended


$ condor_status
Name                             OpSys      Arch   State     Activity LoadAv Mem   ActvtyTime

slot1@ip-10-0-1-126.ec2.internal LINUX      X86_64 Claimed   Busy      0.000 3910  0+00:00:03
slot2@ip-10-0-1-126.ec2.internal LINUX      X86_64 Claimed   Busy      0.000 3910  0+00:00:03

               Total Owner Claimed Unclaimed Matched Preempting Backfill  Drain

  X86_64/LINUX     2     0       2         0       0          0        0      0

         Total     2     0       2         0       0          0        0      0


</code></pre></div>

### Configure a pool password

In this section, we'll configure your personal Condor to use a pool password. This is a simple but effective method of securing Condor's communications to AWS.

Add the following lines to ~/condor-8.7.9/local/condor_config.local. 

<div class="highlighter-rouge"><pre class="highlight"><code>
$ cat  ~/condor-8.7.9/local/condor_config.local


SEC_PASSWORD_FILE = $(LOCAL_DIR)/condor_pool_password
SEC_DAEMON_INTEGRITY = REQUIRED
SEC_DAEMON_AUTHENTICATION = REQUIRED
SEC_DAEMON_AUTHENTICATION_METHODS = PASSWORD
SEC_NEGOTIATOR_INTEGRITY = REQUIRED
SEC_NEGOTIATOR_AUTHENTICATION = REQUIRED
SEC_NEGOTIATOR_AUTHENTICATION_METHODS = PASSWORD
SEC_CLIENT_AUTHENTICATION_METHODS = FS, PASSWORD
ALLOW_DAEMON = condor_pool@*

ALLOW_WRITE = *

</code></pre></div>

You also need to run the following command, which prompts you to enter a password: 
<div class="highlighter-rouge"><pre class="highlight"><code>
$ condor_store_cred -c add -f `condor_config_val SEC_PASSWORD_FILE`
Enter password:
</code></pre></div>

### Tell HTCondor about the open port

By default, HTCondor will use port 9618. If the Linux machine doesn't already have HTCondor installed, and the admin is willing to open that port, then you don't have to do anything. Otherwise, you'll need to add a line like the following to ~/condor-8.7.9/local/condor_config.local, replacing '9618' with whatever port the administrator opened for you.

<div class="highlighter-rouge"><pre class="highlight"><code>
cat ~/condor-8.7.9/local/condor_config.local

COLLECTOR_HOST = $(CONDOR_HOST):9618

</code></pre></div>

## Activate the new configuration

<div class="highlighter-rouge"><pre class="highlight"><code>
$ condor_restart
</code></pre></div>

## Prepare your AWS account
The condor_annex tool includes a -setup command which will prepare your AWS account. 

## Obtaining an Access Key
In order to use AWS, condor_annex needs a pair of security tokens (like a user name and password). Like a user name, the "access key" is (more or less) public information; the corresponding "secret key" is like a password and must be kept a secret

Create those two files now; we'll tell you how to fill them in shortly. By convention, these files exist in your ~/.condor directory, which is where condor_annex -setup will store the rest of the data it needs. 

<div class="highlighter-rouge"><pre class="highlight"><code>
$ mkdir ~/.condor
$ cd ~/.condor
$ touch publicKeyFile privateKeyFile
$ chmod 600 publicKeyFile privateKeyFile
</code></pre></div>

For condor_annex to use, go to the [IAM console](https://console.aws.amazon.com/iam). The following instructions assume you are logged in as a user with the privilege to create new users.

## Obtain a security token from AWS IAM
 
* Click the "Add User" button. 
* Enter name in the User name box; "annex-user" is ok. 
* Click the check box labelled "Programmatic access".
* Click the button labelled "Next: Permissions".
* Select "Attach existing policies directly".
* Type "AdministratorAccess" in the box labelled "Filter".
* Click the check box on the single line that will appear below (labelled "AdministratorAccess").
* Click the "Next: review" button (you may need to scroll down).
* Click the "Create user" button.
* From the line labelled "annex-user", copy the value in the column labelled "Access key ID" to publicKeyFile.
* On the line labelled "annex-user", click the "Show" link in the column labelled "Secret access key"; copy the revealed value to privateKeyFile.
* Hit the "Close" button. 

The 'annex-user' now has full privileges to your account. 

### .Run the Setup Command
The following command will setup your AWS account.
<div class="highlighter-rouge"><pre class="highlight"><code>
$ condor_annex -setup
Creating configuration bucket (this takes less than a minute).. complete.
Creating Lambda functions (this takes about a minute).. complete.
Creating instance profile (this takes about two minutes).. complete.
Creating security group (this takes less than a minute).. complete.
Setup successful.
</code></pre></div>

### Check the Setup
<div class="highlighter-rouge"><pre class="highlight"><code>
$ condor_annex -check-setup
Checking security configuration... OK.
Checking for configuration bucket... OK.
Checking for Lambda functions... OK.
Checking for instance profile... OK.
Checking for security group... OK.
Your setup looks OK.

</code></pre></div>

You're ready to run condor_annex!
### Start an Annex to AWS

One can use HTCondor annex with on-demand instances (or spot instances), we'll need to know two things:

* "MyFirstAnnex" is a fine name for your first annex.
* How many instances do we want. For your first annex, when you're checking to make sure things work, you may only want 1-2 instances. 

<div class="highlighter-rouge"><pre class="highlight"><code>
$ condor_annex -count 1 -annex-name MyFirstAnnex -no-owner
Will request 1 m4.large on-demand instance for 0.83 hours.  Each instance will terminate after being idle for 0.25 hours.
Is that OK?  (Type 'yes' or 'no'): yes
Starting annex...
Annex started.  Its identity with the cloud provider is 'MyFirstAnnex_f3eafb12-9d47-4544-afe9-415a08f669ab'.  It will take about three minutes for the new machines to join the pool.

</code></pre></div>
Check Amazon [EC2 Dashboard](https://console.aws.amazon.com/ec2/v2/home?region=us-east-1#Home:) to see a new instance or do

<div class="highlighter-rouge"><pre class="highlight"><code>
$ condor_status
Name                                OpSys      Arch   State     Activity LoadAv Mem   ActvtyTime

slot1@ip-172-31-16-181.ec2.internal LINUX      X86_64 Unclaimed Idle      0.000 3992  0+00:00:03
slot2@ip-172-31-16-181.ec2.internal LINUX      X86_64 Unclaimed Idle      0.000 3992  0+00:00:31
slot1@ip-172-31-66-71.ec2.internal  LINUX      X86_64 Unclaimed Idle      0.000 3763  0+00:05:03
slot2@ip-172-31-66-71.ec2.internal  LINUX      X86_64 Unclaimed Idle      0.000 3763  0+00:05:03

               Total Owner Claimed Unclaimed Matched Preempting Backfill  Drain

  X86_64/LINUX     4     0       0         4       0          0        0      0

         Total     4     0       0         4       0          0        0      0
</code></pre></div>

These instance will automatically terminate if unused after 0.25 hours. To change this use `-idle X`, where X is in hours. Instance types can be changed using `-aws-on-demand-instance-type` flag.

Note: By default `condor_annex` arranges for your annex's instances to be terminated after 0.83 hours (50 minutes) to save money. You can update this lease anytime using 

<div class="highlighter-rouge"><pre class="highlight"><code>
condor_annex -annex-name MyFirstAnnex -duration 8
Lease updated.
</code></pre></div>

This will update your cluster to 8 hours. 
### Auto run Annex based on jobs in the queue (Event Driven)

Make sure wget is installed in your system. If not install curl
<div class="highlighter-rouge"><pre class="highlight"><code>
$ cd ~/condor-8.7.9 ; which wget
/usr/bin/wget
$ wget 'https://s3-us-west-2.amazonaws.com/htcondor/AnnexAuto.sh'
--2018-11-02 02:50:11--  https://s3-us-west-2.amazonaws.com/htcondor/AnnexAuto.sh
Resolving s3-us-west-2.amazonaws.com (s3-us-west-2.amazonaws.com)... 52.218.245.80
Connecting to s3-us-west-2.amazonaws.com (s3-us-west-2.amazonaws.com)|52.218.245.80|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 688 [application/x-shellscript]
Saving to: ‘AnnexAuto.sh’

100%[===========================================================>] 688         --.-K/s   in 0s      

2018-11-02 02:50:11 (39.7 MB/s) - ‘AnnexAuto.sh’ saved [688/688]

$ chmod a+x AnnexAuto.sh

$ ./AnnexAuto.sh start
</code></pre></div>

There after you can submit your jobs in the queue, annex will bring resources to your HTCondor pool

### Switch off auto submission mode

<div class="highlighter-rouge"><pre class="highlight"><code>
$ cd ~/condor-8.7.9
$ ./AnnexAuto.sh stop
</code></pre></div>

For other options use:

<div class="highlighter-rouge"><pre class="highlight"><code>
$ condor_annex -help
To create an annex:
condor_annex -annex-name <annex-name> -count|-slots <number>

For on-demand instances:
	[-aws-on-demand]
	-count <integer number of instances>

For spot fleet instances:
	[-aws-spot-fleet]
	-slots <integer number of weighted capacity units>

To set the lease or idle durations:
	[-duration <lease duration in decimal hours>]
	[-idle <idle duration in decimal hours>]

To customize the annex's HTCondor configuration:
	[-config-dir </full/path/to/config.d>]

To set the instances' user data:
	[-aws-[default-]user-data[-file] <data|/full/path/to/file> ]

To customize an AWS on-demand annex:
	[-aws-on-demand-instance-type <instance-type>]
	[-aws-on-demand-ami-id <AMI-ID>]
	[-aws-on-demand-security-group-ids <group-ID[,groupID]*>]
	[-aws-on-demand-key-name <key-name>]

To customize an AWS Spot Fleet annex, specify a JSON config file:
	[-aws-spot-fleet-config-file </full/path/to/config.json>]

To specify who may use your annex:
	[-owner <username[, username]*>]
To specify that anyone may use your annex:
	[-no-owner]

To specify the AWS region in which to create your annex:
	[-aws-region <region>]

To reprint this help:
	[-help]

Expert mode (specify account):
	[-aws-access-key-file </full/path/to/access-key-file>]
	[-aws-secret-key-file </full/path/to/secret-key-file>]
	[-aws-ec2-url https://ec2.<region>.amazonaws.com]
	[-aws-events-url https://events.<region>.amazonaws.com]
	[-aws-lambda-url https://lambda.<region>.amazonaws.com]
	[-aws-s3-url https://s3.<region>.amazonaws.com]

Expert mode (specify implementation details):
	[-aws-spot-fleet-lease-function-arn <sfr-lease-function-arn>]
	[-aws-on-demand-lease-function-arn <odi-lease-function-arn>]
	[-aws-on-demand-instance-profile-arn <instance-profile-arn>]

OR, to do the one-time setup for an AWS region:
condor_annex [-aws-region <region>] -setup [</full/path/to/access-key-file> </full/path/to/secret-key-file> [<CloudFormation URL>]]

OR, to check if the one-time setup has been done:
condor_annex [-aws-region <region>] -check-setup

OR, to check the status of your annex(es) in a region:
condor_annex [-aws-region <region>] -status [-annex[-name] <annex-name>] [-classad[s]]

OR, to reset the lease on an existing annex:
condor_annex [-aws-region <region>] -annex[-name] <annex-name> -duration <lease duration in decimal hours>
</code></pre></div>

### Monitor your Annex

<div class="highlighter-rouge"><pre class="highlight"><code>
$ condor_annex status
Name                               OpSys      Arch   State     Activity     Loa

slot1@ip-172-31-48-84.ec2.internal LINUX      X86_64 Unclaimed Benchmarking  0.
slot2@ip-172-31-48-84.ec2.internal LINUX      X86_64 Unclaimed Idle          0.

               Total Owner Claimed Unclaimed Matched Preempting Backfill  Drain

  X86_64/LINUX     2     0       0         2       0          0        0      0
         Total     2     0       0         2       0          0        0      0


</code></pre></div>

You can also get a report about the instances which have not joined your pool: 

<div class="highlighter-rouge"><pre class="highlight"><code>
$ condor_annex -annex MyFirstAnnex -status
STATE          COUNT
pending            1
TOTAL              1

Instances not in the pool, grouped by state:
pending i-06928b26786dc7e6e
</code></pre></div>

### File Transfer from Amazon S3 using HTCondor
<div class="highlighter-rouge"><pre class="highlight"><code>

ec2_access_key_id = /home/local/yourlogin/.condor/aws_access_key
ec2_secret_access_key = /home/local/yourlogin/.condor/aws_secret_key
transfer_input_files = s3://chtc-yourbucket-test/foo

</code></pre></div>

### Multiple Annexes
<div class="highlighter-rouge"><pre class="highlight"><code>
$ condor_status -annex
slot1@ip-172-31-48-84.ec2.internal  LINUX     X86_64 Unclaimed Idle 0.640 3767
slot2@ip-172-31-48-84.ec2.internal  LINUX     X86_64 Unclaimed Idle 0.640 3767
slot1@ip-111-48-85-13.ec2.internal  LINUX     X86_64 Unclaimed Idle 0.640 3767
slot2@ip-111-48-85-13.ec2.internal  LINUX     X86_64 Unclaimed Idle 0.640 3767

              Total Owner Claimed Unclaimed Matched Preempting Backfill  Drain
 X86_64/LINUX     4     0       0         4       0          0        0      0
        Total     4     0       0         4       0          0        0      0

$ condor_annex status
Name                               OpSys      Arch   State     Activity     Loa

slot1@ip-172-31-48-84.ec2.internal LINUX      X86_64 Unclaimed Benchmarking  0.
slot2@ip-172-31-48-84.ec2.internal LINUX      X86_64 Unclaimed Idle          0.

               Total Owner Claimed Unclaimed Matched Preempting Backfill  Drain

  X86_64/LINUX     2     0       0         2       0          0        0      0
         Total     2     0       0         2       0          0        0      0

Instance ID         not in Annex  Status  Reason (if known)
i-075af9ccb40efb162 NamelessTestA running -
i-0bc5e90066ed62dd8 NamelessTestA running -
i-02e69e85197f249c2 NamelessTestB running -
i-0385f59f482ae6a2e NamelessTestB running -
i-06191feb755963edd NamelessTestB running -
i-09da89d40cde1f212 NamelessTestC running -

</code></pre></div>

### Stop an Annex
<div class="highlighter-rouge"><pre class="highlight"><code>
$ condor_off -annex MyFirstAnnex
Sent "Kill-Daemon" command for "master" to master ip-172-31-48-84.ec2.internal
</code></pre></div>
### Stop Multiple Annexes
<div class="highlighter-rouge"><pre class="highlight"><code>
$ condor_off -annex
Sent "Kill-Daemon" command for "master" to master ip-172-31-48-84.ec2.internal
Sent "Kill-Daemon" command for "master" to master ip-111-48-85-13.ec2.internal
</code></pre></div>

## Annex using Spot Fleet
condor_annex can make use of AWS' Spot Fleet to help reduce the cost of your instances. Consult the [manual]( http://research.cs.wisc.edu/htcondor/manual/v8.7.1/6_2HTCondor_Annex.html#SECTION00723100000000000000) for more information

## Additional: Cleanup condor annex setup

There is not yet a way to automatically cleanup the setup, but it won't cost you anything extra to leave your account setup for condor_annex indefinitely. If, however, you want to cleanup the full annex, do the following

* Delete [CloudFormation console entires](https://console.aws.amazon.com/cloudformation/home?region=us-east-1#/stacks?filter=active) begin with 'HTCondorAnnex-'. 
* Go to the [key pair console](https://console.aws.amazon.com/ec2/v2/home?region=us-east-1#KeyPairs:sort=keyName) and delete the 'HTCondorAnnex-KeyPair' key. 
* Remove the private key stored in `~/.condor/HTCondorAnnex-KeyPair.pem`


## Additional: Create a security group

On AWS, a "security group" is a set of firewall rules; it defines which machines can use the services your instance may provide. Specifically, for the annex to work, you'll need to allow (at least) the Linux machine you're using to connect to the instances' HTCondor service. (These instructions include an open port for SSH, as well, just in case that becomes necessary.) For simplicity, these instructions allow connections to the SSH and HTCondor services from anywhere. If you know the public IP address of the Linux machine you're using, you can enter that address instead of selecting "Anywhere" in those two steps (select "Custom" and type the address in the box).

To create the security group, go to the security group console; log in if you need to. Then:

    1. Click the "Create Security Group" button.
    2. Enter a name; "HTCondorAnnexSG" is a good one.
    3. Enter a description; "Allows SSH and HTCondor from anywhere" would be accurate.
    4. Make sure that the "Inbound" tab (the default) is selected.
    5. Click the "Add rule" button. Change the left-most drop-down box from "Custom TCP Rule" to "SSH"; change the right-most drop-down box from "Custom" to "Anywhere".
    6. Click the "Add rule" button again. This time, change the second text box to read "9618" (its column is labelled "Port Range"); also change the right-most drop-down box from "Custom" to "Anywhere".
    7. Click the "Create" button. 

You'll now see a list of security groups. The second column is the group name; find the name you entered when you created the group ("HTCondorAnnexSG") and record its security group ID (the column to the left). Where you see SecurityGroupID in the following instructions, replace it with the ID you recorded here.

