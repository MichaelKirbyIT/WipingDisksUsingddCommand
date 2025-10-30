<h1>Wiping(zeroing) a Disk with the dd Command</h1>

<h2>Description</h2>
Using Linux operating system dd command to wipe a disk partition. The dd command in Linux is used for many tasks related to IT. Listed below are some of the main tasks it can perform:<br />
<ul>
  <li>Copy and convert data</li>
  <li>Disk imaging and cloning </li>
  <li>Creating bootable USB drives </li>
  <li>Wiping or zeroing out disks</li>
  <li>In some cases data recovery</li>
</ul>
<p>This lab will demonstrate how to use the dd command in Linux to wipe or zero out a disk. By copying from /dev/zero (a source of infinite null bytes) to a disk or partition, dd can effectively wipe out data, making it unrecoverable by standard means.</p>
<br />


<h2>Languages and Utilities Used</h2>

- <b>Linux Command Line, dd, Linux disk commands</b> 

<h2>Environments Used </h2>

- <b>Windows 11, Kali Linux</b>

<h2>Program walk-through:</h2>

<h3>Part 1: Locate available disks on Linux
</h3>

<p>Load up a Kali Linux virtual machine</p>

<br />

<p>Note: this lab was done with Kali Linux Installer image since it requires the ability to add multiple drives to partition in order to wipe an empty drive and not the drive with the operating system on it</p>

<br />

<p>Use the command below to list the disks on the machine</p>
<ul>
  <li>sudo fdisk -l</li>
  <li>Enter the password for the user</li>
</ul>

<img src="https://i.imgur.com/62j8YNP.png" height="80%" width="80%" alt="fdisk list"/>

<p>Notice that there are multiple disks, /dev/sda is where the operating system is, /dev/sdb is the disk used for the wipe in this demonstration.</p>

<br />

<p>In order to section out a partition on /dev/sdb enter the following command</p>
<ul>
  <li>sudo fdisk /dev/sdb</li>
</ul>

<img src="https://i.imgur.com/m1ZIMuu.png" height="80%" width="80%" alt="partition sdb1"/>

<p>Press Enter n for new partition</p>

<img src="https://i.imgur.com/3HRKdPC.png" height="80%" width="80%" alt="n for new partition"/>

<p>Press Enter to use default p (primary)</p>

<img src="https://i.imgur.com/jiG06IY.png" height="80%" width="80%" alt="primary default response"/>

<p>Press Enter to use default number 1</p>

<p>Press Enter for the first sector defaults</p>

<img src="https://i.imgur.com/BQA16rm.png" height="80%" width="80%" alt="first sector"/>

<p>Press Enter for the last sector defaults</p>

<img src="https://i.imgur.com/PFAJ4tJ.png" height="80%" width="80%" alt="last sector"/>

<p>Enter w to write this to the partition table</p>

<img src="https://i.imgur.com/CphKDmU.png" height="80%" width="80%" alt="write to the partition table"/>

<p>Enter the following command to list the disks to check the partition</p>
<ul>
  <li>sudo fdisk -l</li>
</ul>

<img src="https://i.imgur.com/BJFvHrZ.png" height="80%" width="80%" alt="fdisk with new partition"/>

<p>Notice at the bottom, it now lists /dev/sdb1 which is the partition that was just created</p>

<h3>Part 2: Format the new partition so that it is usable
</h3>

<p>Enter the following command to make a file system on the disk</p>
<ul>
  <li>sudo mkfs -t ext4 /dev/sdb1</li>
</ul>

<img src="https://i.imgur.com/FzMPW0q.png" height="80%" width="80%" alt="make new file system on sdb1"/>

<p>There is now a usable file system on the virtual machine</p>

<p>In order to make sure it is accessible with a directory mount point enter the following command</p>
<ul>
  <li>sudo mkdir /datavol</li>
  <li>This will make a directory within the root directory</li>
</ul>

<p>To mount the /dev/sdb1 to that /datavol folder enter the following command</p>
<ul>
  <li>sudo mount /dev/sdb1 /datavol</li>
  <li>Linux uses folder mount points instead of drive letters like windows would use</li>
</ul>

<img src="https://i.imgur.com/k1Ceeg7.png" height="80%" width="80%" alt="mount /datavol to /sdb1"/>

<p>Navigate to the new /datavol </p>
<ul>
  <li>cd /datavol</li>
</ul>

<img src="https://i.imgur.com/eird1Zu.png" height="80%" width="80%" alt="cd datavol"/>

<h3>Part 3: Creating sample files on the new /datavol folder on the /dev/sdb1 disk to wipe for the demonstration
</h3>

<p>Enter the following command</p>
<ul>
  <li>sudo touch /datavol/file{1,2,3,4,5,6,7,8}.txt</li>
  <li>Touch will create files in the datavol directory, named file 1-8</li>
  <li>ls to view the newly created files</li>
</ul>

<img src="https://i.imgur.com/Q12eTbV.png" height="80%" width="80%" alt="add files 1-8"/>

<h3>Part 4: Wipe/zero the disk partition using the dd command
</h3>

<p>Upon further research into zeroing and when to use what disk sanitization method, I found a chart which explains zeroing, secure erase, degaussing, physical destruction and cryptographic erasure.</p>

<img src="https://i.imgur.com/Kn4xy0A.png" height="80%" width="80%" alt="data sanitization table"/>

<p>The Zeroing process overwrites all data on a disk with a single pass of binary zeros. It can be used for HDDs and SSDs, is sufficient by NIST SP 800-88 for erasing personal or non-sensitive data, and can make the drive usable again for the organization.</p>

<p>Check to see if the drive is mounted by entering the following command. If the disk is mounted, zeroing might cause corruption in the disk while rewriting it</p>
<ul>
  <li>mount | grep /dev/sdb1</li>
  <li>This will return information if a device is mounted like the mount point and file system</li>
</ul>

<img src="https://i.imgur.com/im9omqE.png" height="80%" width="80%" alt="mounted information returned"/>

<p>Notice that information is returned and the device is mounted</p>

<p>Before zeroing a drive, unmount the drive</p>
<ul>
  <li>cd to navigate to the root directory</li>
  <li>sudo umount /dev/sdb1</li>
</ul>

<img src="https://i.imgur.com/AkERVAq.png" height="80%" width="80%" alt="unmount /sdb1"/>

<p>Enter the command below in order to double check that the disk is not mounted</p>
<ul>
  <li>mount | grep /dev/sdb1</li>
</ul>

<img src="https://i.imgur.com/KOtYPlm.png" height="80%" width="80%" alt="check if unmounted disk"/>

<p>Now that the disk is not mounted zero the drive</p>

<p>In order to zero a drive using the dd command enter the following</p>
<ul>
  <li>sudo dd if=/dev/zero of=/dev/sdb1 </li>
  <li>Be very careful with the file paths as this can not be undone, the file path following if is the zeroing command, the file path following of is the disk that will be zeroed</li>
  <li>Depending on the size of the disk this may take some time, the drive in the demonstration is 10 GB so it was relatively quick</li>
</ul>

<img src="https://i.imgur.com/N7Vmwv8.png" height="80%" width="80%" alt="dd command to zero disk"/>

<p>Zero Complete! In order to check that the disk has been wiped, make the file system again for sdb1 with the following command</p>
<ul>
  <li>sudo mkfs -t ext4 /dev/sdb1</li>
</ul>

<img src="https://i.imgur.com/dnlMDmZ.png" height="80%" width="80%" alt="remake file system to check if wiped"/>

<p>Navigate to datavol again and list the contents to confirm its empty with the following commands</p>
<ul>
  <li>cd /datavol</li>
  <li>ls</li>
</ul>

<img src="https://i.imgur.com/jDl7K4M.png" height="80%" width="80%" alt="list empty datavol file"/>

<h3>Summary</h3>

<p>There are many ways to perform disk sanitization on drives, zeroing is a common way to wipe a drive using Linux. This process will be used to wipe drives with non sensitive data on it according to NIST SP 800-88. The process does not put a lot of ware on the disk as it is only 1 pass through the data. The result is a wiped disk ready to be reused by the organization.</p>
