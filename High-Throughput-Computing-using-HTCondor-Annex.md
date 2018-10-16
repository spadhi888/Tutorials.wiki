These tutorials will show how to create a HTCondor based Computing Cluster that elastically expand to Amazon Web Services (AWS) for batch processing. Details of HTCondor can be found [here](http://research.cs.wisc.edu/htcondor/manual/v8.7/index.html)

# Objectives

* Tutorial I: Launch an on-prem HTCondor cluster to bring resources from Amazon EC2 instances.
  * Submit jobs that are queued by the HTCondor scheduler (schedd) and executed on the worker nodes in Amazon EC2
  * Integrate AWS Monitoring, Logging and other services to the HTCondor Cluster

* Tutorial II: Launch a HTCondor cluster on AWS to bring resources frpm on-prem as well as Amazon EC2 instances.

Before using HTCondor bursting methods (condor_annex) to use AWS for the first time, we'll have to do three things:

  * Install a personal Condor
  * Prepare your AWS account
  * Configure condor_annex 

## Install a Personal Condor

We recommend that you install a personal condor to make use of condor_annex; it's simpler to configure.

These instructions assume you can create a directory named condor-8.7.9 in your home directory; adjust accordingly if you want to install HTCondor somewhere else. If HTCondor is already installed, you can skip this step.

Download 8.7.9 release from the "tarballs" section that matches your Linux version from [here](https://researfch.cs.wisc.edu/htcondor/downloads/). If you don't know your Linux version, ask your system administrator. For Ubuntu 16.04.5, we use condor-8.7.9-x86_64_Ubuntu16-stripped.tar.gz.

<div class="highlighter-rouge"><pre class="highlight"><code>
$ cat /etc/issue
Ubuntu 16.04.5 LTS \n \l
$ ls -ltr condor-8.7.9-x86_64_Ubuntu16-stripped.tar.gz 
-rw-rw-r-- 1 spadhi spadhi 23635992 Oct 15 20:34 condor-8.7.9-x86_64_Ubuntu16-stripped.tar.gz
$ mkdir ~/condor-8.7.9; cd ~/condor-8.7.9; mkdir local
$ tar -z -x -f ~/condor-8.7.9-*-stripped.tar.gz
$ ./condor-8.7.9-*-stripped/condor_install --local-dir `pwd`/local --make-personal-condor
$ . ./condor.sh
$ condor_master
</code></pre></div>

### Test the HTCondor setup
<div class="highlighter-rouge"><pre class="highlight"><code>
$ condor_q

-- Schedd: spadhi-yoga : <127.0.0.1:40660?... @ 10/15/18 20:38:27
OWNER BATCH_NAME      SUBMITTED   DONE   RUN    IDLE   HOLD  TOTAL JOB_IDS

Total for query: 0 jobs; 0 completed, 0 removed, 0 idle, 0 running, 0 held, 0 suspended 
Total for all users: 0 jobs; 0 completed, 0 removed, 0 idle, 0 running, 0 held, 0 suspended

$ condor_status -any
MyType             TargetType         Name                                     

Collector          None               Personal Condor at 127.0.0.1@spadhi-yoga 
Machine            Job                slot1@spadhi-yoga                        
Machine            Job                slot2@spadhi-yoga                        
Machine            Job                slot3@spadhi-yoga                        
Machine            Job                slot4@spadhi-yoga                        
Scheduler          None               spadhi-yoga                              
DaemonMaster       None               spadhi-yoga                              
Negotiator         None               spadhi-yoga                              
Accounting         none               <none>                             

</code></pre></div>

We should also try to submit a job; create the following file 

<div class="highlighter-rouge"><pre class="highlight"><code>
$ cat sleep.submit

executable = /bin/sleep
arguments = 500
queue

$ condor_submit sleep.submit
Submitting job(s).
1 job(s) submitted to cluster 1.

$ condor_reschedule
$ condor_q


-- Schedd: spadhi-yoga : <127.0.0.1:40660?... @ 10/15/18 20:45:25
OWNER  BATCH_NAME    SUBMITTED   DONE   RUN    IDLE  TOTAL JOB_IDS
spadhi ID: 1       10/15 20:44      _      1      _      1 1.0

Total for query: 1 jobs; 0 completed, 0 removed, 0 idle, 1 running, 0 held, 0 suspended 
Total for all users: 1 jobs; 0 completed, 0 removed, 0 idle, 1 running, 0 held, 0 suspended

$ condor_status
Name              OpSys      Arch   State     Activity LoadAv Mem   ActvtyTime

slot1@spadhi-yoga LINUX      X86_64 Claimed   Busy      0.000 3978  0+00:00:03
slot2@spadhi-yoga LINUX      X86_64 Unclaimed Idle      0.000 3978  0+00:05:03
slot3@spadhi-yoga LINUX      X86_64 Unclaimed Idle      0.000 3978  0+00:05:03
slot4@spadhi-yoga LINUX      X86_64 Unclaimed Idle      0.000 3978  0+00:05:03

               Total Owner Claimed Unclaimed Matched Preempting Backfill  Drain

  X86_64/LINUX     4     0       1         3       0          0        0      0

         Total     4     0       1         3       0          0        0      0

</code></pre></div>

### Configure public interface

The default personal Condor uses the "loopback" interface, which means it won't talk to anyone other than itself. For condor_annex to work, the personal condor needs to use the Linux machine's public interface. In most cases, that's as simple as adding the following lines to ~/condor-8.7.9/local/condor_config.local. 

<div class="highlighter-rouge"><pre class="highlight"><code>
$ cat   ~/condor-8.7.9/local/condor_config.local

NETWORK_INTERFACE = *
CONDOR_HOST = $(FULL_HOSTNAME)
</code></pre></div>

Restart HTCondor to force the changes to take effect: 
<div class="highlighter-rouge"><pre class="highlight"><code>
$ condor_restart
Sent "Restart" command to local master
</code></pre></div>

### Configure a pool password

In this section, we'll configure your personal Condor to use a pool password. This is a simple but effective method of securing Condor's communications to AWS.

Add the following lines to ~/condor-8.7.9/local/condor_config.local. 

<div class="highlighter-rouge"><pre class="highlight"><code>
$ cat   ~/condor-8.7.9/local/condor_config.local

NETWORK_INTERFACE = *
CONDOR_HOST = $(FULL_HOSTNAME)

SEC_PASSWORD_FILE = $(LOCAL_DIR)/condor_pool_password
SEC_DAEMON_INTEGRITY = REQUIRED
SEC_DAEMON_AUTHENTICATION = REQUIRED
SEC_DAEMON_AUTHENTICATION_METHODS = PASSWORD
SEC_NEGOTIATOR_INTEGRITY = REQUIRED
SEC_NEGOTIATOR_AUTHENTICATION = REQUIRED
SEC_NEGOTIATOR_AUTHENTICATION_METHODS = PASSWORD
SEC_CLIENT_AUTHENTICATION_METHODS = FS, PASSWORD
ALLOW_DAEMON = condor_pool@*
</code></pre></div>

You also need to run the following command, which prompts you to enter a password: 
<div class="highlighter-rouge"><pre class="highlight"><code>
$ condor_store_cred -c add -f `condor_config_val SEC_PASSWORD_FILE`
Enter password:
</code></pre></div>

### Tell HTCondor about the open port

By default, HTCondor will use port 9618. If the Linux machine doesn't already have HTCondor installed, and the admin is willing to open that port, then you don't have to do anything. Otherwise, you'll need to add a line like the following to ~/condor-8.7.9/local/condor_config.local, replacing '9618' with whatever port the administrator opened for you.

<div class="highlighter-rouge"><pre class="highlight"><code>
~/condor-8.7.9/local/condor_config.local
COLLECTOR_HOST = $(FULL_HOSTNAME):9618
</code></pre></div>

### Activate the new configuration

<div class="highlighter-rouge"><pre class="highlight"><code>
$ condor_restart
</code></pre></div>

## Prepare your AWS account

The current version of condor_annex still needs a little help from you to do its job. There are five pieces that need to be placed in the cloud; we provide three of the pieces, but you need to put them in place for us. (AWS will create the other two for you when you ask.) Instructions for each of these pieces follows; don't worry if you don't know what any of them mean or do -- the instructions will explain what you need to know.

    1. A (private) S3 bucket
    2. An EC2 instance profile
    3. An AWS Lambda function
    4. A security group
    5. An SSH key pair. 

We'll be using the "us-east-1" region throughout.

# Create a (private) S3 bucket

An S3 bucket is a place in the AWS cloud where you can store files. condor_annex stores the dynamic configuration the instances in your annex will need in an S3 bucket. If the bucket is private, than only you can read the files in it -- allowing your instances, and only your instances, to read those files is what the next step is for. These two steps make it possible for condor_annex to securely share the password you entered earlier.

To create an S3 bucket, go to the S3 console; log in if you need to. Then:

    1. Click the "Create Bucket" button.
    2. Enter a name at the prompt. Amazon makes this harder than it needs to be by requiring that the bucket name is unique. A name like 'annex-<username>-<year>-<month>-<day>' (where you replace <things> with their actual values) has a good chance of being unique; condor_annex does not require a particular style of name. Where you see s3PrivateBucket in the following instructions, replace it with the name you entered here.
    3. Select the "US Standard" region.
    4. Click the "Create" button. 

Thankfully, the default for newly-created bucket is to be private.

# Create an EC2 instance profile

On EC2, an "instance profile" is a way to associate a "role" with an instance. A "role" is collection of privileges that the instance would not otherwise have. Specifically, each annex instance needs to have the privilege to download its dynamic configuration from the otherwise-private S3 bucket you just created. We've created a CloudFormation template which creates the instance profile and role for you.

To create the instance profile, go to the CloudFormation console; log in if you need to. Then:

    1. Click the "Create Stack" button.
    2. Choose "Specify an Amazon S3 template URL" and enter "https://s3.amazonaws.com/condor-annex/role-6.json".
    3. Click the "Next" button.
    4. Name the stack; "HTCondorAnnexInstanceProfile" is a good name.
    5. Type s3PrivateBucket in the field labeled "S3BucketName".
    6. Click the "Next" button.
    7. You don't need to change anything on this (the "Options") page. Click the "Next" button.
    8. Check the box next to "I acknowledge" (down near the bottom) and click the "Create" button (where the "Next" button was).
    9. AWS will display a list of stacks; wait for the one you just created (it may be the only one) to have "CREATE_COMPLETE" in the column labelled "Status". You may need to refresh (use the circling-arrow button) to update the list.
    10. Select the stack you just created (click on the status rather than the name), and then select the "Outputs" tab.
    11. Copy the long string labelled "InstanceProfileARN"; where you see InstanceProfileARN in the following instructions, replace it with the string you copied here. 

# Create an AWS Lambda function

An AWS Lambda function is a way of running (usually small snippets of) code on AWS without starting an instance. condor_annex uses this ability to ensure that the duration you specify when starting an annex is not exceeded, even if the Linux machine is longer running when the lease expires. We've created a CloudFormation template which creates and configures the Lambda function for you.

To create the instance profile, go to the CloudFormation console; log in if you need to. Then (these instructions should look familiar):

    1. Click the "Create Stack" button.
    2. Choose "Specify an Amazon S3 template URL" and enter "https://s3.amazonaws.com/condor-annex/template-6.json".
    3. Click the "Next" button.
    4. Name the stack; "HTCondorAnnexLambdaFunction" is a good name.
    5. Click the "Next" button.
    6. You don't need to change anything on this (the "Options") page. Click the "Next" button.
    7. Check the box next to "I acknowledge" (down near the bottom) and click the "Create" button (where the "Next" button was).
    8. AWS will display a list of stacks; wait for the one you just created to enter the "CREATE_COMPLETE" state. You may need to refresh (use the circling-arrow button) to update the list.
    9. Select the stack you just created (click on the status rather than the name), and then select the "Outputs" tab.
    10. Copy the long string labelled "odiLeaseFunctionARN"; where you see odiLeaseFunctionARN in the following instructions, replace it with the string you copied here.
    11. Copy the long string labelled "sfrLeaseFunctionARN"; where you see sfrLeaseFunctionARN in the following instructions, replace it with the string you copied here. 

# Create a security group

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

# Create an SSH key pair

You'll only need this if something goes wrong, but in that case, you'll need it really badly. An SSH key pair allows you to log in (via SSH) to an instance started with the specified key pair. (You probably used SSH to log in to the Linux machine you've been using.)

Go to the EC2 console; log in if you need to. Then:

    1. Click the "Create Key Pair" button.
    2. Name the key pair "annex-key-pair".
    3. Click the "Create" button.
    4. Your browser will automatically prompt you about downloading a file called "annex-key-pair.pem". Save this file somewhere private. 

If you transfer that file to the Linux machine, you can run ssh -i annex-key-pair.pem ec2-user@instanceAddr to log in; non-Linux SSH clients should be able to use the .pem file (and log in as 'ec2-user') as well, but those instructions are out of scope for this document. (You can obtain an instance's address from the EC2 console.) 

# Setting up for AWS access

Once you have created an annex user in the AWS IAM web interface, you will to run aws configure on the HTCondor submit host (training.osgconnect.net). When prompted, enter your AWS Access Key, AWS Secret Access Key from your saved credentials.csv file. You will also need to set the default region to us-east-1, and change the default output format type to json, as shown below:

<div class="highlighter-rouge"><pre class="highlight"><code>
[osguser00@training ~]$ aws configure
AWS Access Key ID [None]: ****************4FSQ
AWS Secret Access Key [None]: ****************RbV6
Default region name [None]: us-east-1
Default output format [None]: json
</code></pre></div>

# setup-annex

To launch HTCondor workers on AWS, you’ll need to run the setup-annex script provided on training.osgconnect.net. This script requires the following three options:

<div class="highlighter-rouge"><pre class="highlight"><code>
--keypair : The name of the keypair installed into the root account of the Annex 
--vpc     : The Virtual Private Cloud to be used by HTCondor Annex
--subnets : The subnetwork used in your VPC
</code></pre></div>

For example:

<div class="highlighter-rouge"><pre class="highlight"><code>
[osguser00@training ~]$ setup-annex --keypair lb-condor-test --vpc vpc-c4c27ca1 --subnets subnet-a4958b8c
Using 'hnqcr3juafqfx7pg' as project ID.
The stack will be named 'htcondor-annex-condor-grid-uchicago-edu-hnqcr3juafqfx7pg'.
Checking to see if annex already exists... no.
Checking VPC for suitability:
    DNS resolution... enabled
    DNS hostnames... enabled
VPC is suitable.
Creating private S3 bucket to store pool password... done.
Uploading pool password file... done.
Uploading config file... done.
Starting annex (creating stack)... done.
Waiting for annex to create autoscaling groups... currently 0....................... .......................... done.
Splitting annex's desired size among 1 autoscaling groups... 1 done.
Waiting for annex to become size 6... currently 0........... done.
Waiting for count of annex instances in pool to become 5... done.
</code></pre></div>

For purposes of the demo, the setup-annex helper script will create 1 worker node with a spot market bid of $0.30/hr. Each worker node has 4 cores and 7.5GB of RAM.

# Running jobs on the EC2 instances

Run the tutorial:

# Tutorial jobs

<div class="highlighter-rouge"><pre class="highlight"><code>
 #!/bin/bash
 # short.sh: a short discovery job
printf "Start time: "; /bin/date
printf "Job is running on node: "; /bin/hostname
printf "Job running as user: "; /usr/bin/id
printf "Job is running in directory: "; /bin/pwd
echo
echo "Working hard..."
sleep 20
echo "Science complete!"
</code></pre></div>

# HTCondor submit file

So far, so good! Let's look at a the submit file ec2-job.submit

<div class="highlighter-rouge"><pre class="highlight"><code># The UNIVERSE defines an execution environment. You will almost always use VANILLA.
Universe = vanilla
#These are good base requirements for your jobs on OSG. It is specific on OS and
#OS version, core cound and memory, and wants to use the software modules. 
#This is the default recommended OSG requirements:
#Requirements = OSGVO_OS_STRING == "RHEL 6" &amp;&amp; Arch == "X86_64" &amp;&amp;  HAS_MODULES == True
#To make sure we are only running on EC2, use regex matching on the Machine attribute
Requirements = regexp("ec2.internal", Machine) 
request_cpus = 1
request_memory = 1 GB

#EXECUTABLE is the program your job will run It's often useful
#to create a shell script to "wrap" your actual work.
Executable = short.sh
Arguments = 

#ERROR and OUTPUT are the error and output channels from your job
#that HTCondor returns from the remote host.
Error = job.$(Cluster).$(Process).error
Output = job.$(Cluster).$(Process).output

#The LOG file is where HTCondor places information about your
#job's status, success, and resource consumption.
Log = job.log

#Send the job to Held state on failure. 
on_exit_hold = (ExitBySignal == True) || (ExitCode != 0)

#Periodically retry the jobs every 1 hour, up to a maximum of 5 retries.
periodic_release =  (NumJobStarts &lt; 5) &amp;&amp; ((CurrentTime - EnteredCurrentStatus) &gt; 60*60)

#QUEUE is the "start button" - it launches any jobs that have been
#specified thus far.
Queue 1
</code></pre>
</div>



# Submit the job

Submit the job using condor_submit:
<div class="highlighter-rouge"><pre class="highlight"><code>
$ condor_submit ec2-job.submit
Submitting job(s). 
1 job(s) submitted to cluster 823.
</code></pre></div>

# Check the job status

The condor_q command tells the status of currently running jobs. Generally you will want to limit it to your own jobs:
<div class="highlighter-rouge"><pre class="highlight"><code>
$ condor_q netid
-- Submitter: login01.osgconnect.net : <128.135.158.173:43606> : login01.osgconnect.net
 ID      OWNER            SUBMITTED     RUN_TIME ST PRI SIZE CMD
 823.0   netid           8/21 09:46   0+00:00:06 R  0   0.0  short.sh
1 jobs; 0 completed, 0 removed, 0 idle, 1 running, 0 held, 0 suspended
</code></pre></div>
You can also get status on a specific job cluster:
<div class="highlighter-rouge"><pre class="highlight"><code>
$ condor_q 823
-- Submitter: login01.osgconnect.net : <128.135.158.173:43606> : login01.osgconnect.net
 ID      OWNER            SUBMITTED     RUN_TIME ST PRI SIZE CMD
 823.0   netid           8/21 09:46   0+00:00:10 R  0   0.0  short.sh
1 jobs; 0 completed, 0 removed, 0 idle, 1 running, 0 held, 0 suspended
</code></pre></div>
Note the ST (state) column. Your job will be in the I state (idle) if it hasn't started yet. If it's currently scheduled and running, it will have state R (running). If it has completed already, it will not appear in condor_q.
# Check the job output

Once your job has finished, you can look at the files that HTCondor has returned to the working directory. If everything was successful, it should have returned:

* a log file from HTCondor for the job cluster: jog.log
* an output file for each job's output: job.output
* an error file for each job's errors: job.error

Read the output file. It should be something like this:
<div class="highlighter-rouge"><pre class="highlight"><code>
$ cat job.output
Start time: Wed Aug 21 09:46:38 CDT 2013
Job is running on node: ip-12.12.12.12
Job running as user: uid=58704(osg) gid=58704(osg) groups=58704(osg)
Job is running in directory: /var/lib/condor/execute/dir_2120
Sleeping for 10 seconds...
</code></pre></div>


The ip-NNN.NNN.NNN.NNN indicates that the job ran in the EC2 instance.
# Jobs across Amazon EC2

We will now edit the ec2-job.submit file, so that the requirements expression allows the job to go to either OSG or EC2. The new requirements line should read:
<div class="highlighter-rouge"><pre class="highlight"><code>
Requirements = regexp("ec2.internal", Machine) || (OSGVO_OS_STRING == "RHEL 6" && Arch == "X86_64")
</code></pre></div>
Let's also run a set of jobs. Change the queue line to read:
<div class="highlighter-rouge"><pre class="highlight"><code>
Queue 20
</code></pre></div>

The submit the job again.
# Where did jobs run?

When we start submitting many simultaneous jobs into the queue, it might be worth looking at where they run. To get that information, we'll use the condor_history command from quickstart tutorial.Change the job id (942) to the job id provided by the condor_submit command:
<div class="highlighter-rouge"><pre class="highlight"><code>
[netid@login01 log]$ condor_history -format '%s\n' LastRemoteHost 942 | cut -d@ -f2 | cut -d. -f2,3 | distribution --height=100
Val          |Ct (Pct)     Histogram
ec2.internal |456 (46.77%) +++++++++++++++++++++++++++++++++++++++++++++++++++++
uchicago.edu |422 (43.28%) +++++++++++++++++++++++++++++++++++++++++++++++++
local        |28 (2.87%)   ++++
t2.ucsd      |23 (2.36%)   +++
phys.uconn   |12 (1.23%)   ++
tusker.hcc   |10 (1.03%)   ++
...
</code></pre></div>

The distribution program reduces a list of hostnames to a set of hostnames with no duplication (much like sort | uniq -c), but additionally plots a distribution histogram on your terminal window. This is nice for seeing how Condor selected your execution endpoints.
