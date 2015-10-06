#Background

  - Backups are systems for duplicating one’s data and storing it in another place
  - Data loss is a fundamental, widespread problem of computing
  - 25% of PC users experience data loss every year
  - 100% of all data storage devices will fail [1]
  - Data loss can bring business and development to a halt: 7 out of 10 of small businesses that experience major data loss go out of business in a year [1]
  - Estimated $18.2 Billion Annual Data Loss Cost in U.S. [2]

In 1998, a technician at Pixar was hard at work rendering Toy Story 2 frame by frame when he realized that, strangely, some of the required object resources were missing.  As he refreshed his current directory he was shocked to find only 4 instead of the 40 that he expected. In a full blown panic, he called the office where the mainframe was stored and told them to “unplug the machine!”  After they had done so and then brought the system back up, they discovered that 90% of the company’s entire work in the last two months on Toy Story 2 had been deleted.  It turned out that someone had run the “rm –rf *” command on the company’s Unix system, compelling their servers to delete every single file.  No problem, they could simply restore everything from their backups, right?  Wrong; their magnetic tape backup system had been experiencing problems for months, rendering much of their data permanently lost.  If not for the fact that one worker had happened to bring back a copy of the entire film back home and could restore it, thousands of man-hours of work would have gone to waste.

	Data loss is a fundamental, widespread problem in computing.  In a single year, 25% of PC users will lose their data.  Furthermore, 100% of all data storage technologies, ranging from magnetic tapes to hard drives to solid state storage, will inevitably fail.1  Data loss is not only unavoidable, it is potentially devastating.  7 out of 10 small businesses that experience major data loss go out of business in a year.1  Moreover, the U.S. loses an estimated $18.2 Billion every year due to data loss.2  Almost every industry relies on accurately storing and accessing information, whether this be in the form of financial archives, software developmental codes, customer data, order records, etc.  Without backups, which are systems for duplicating one’s data and storing it in another place, most industries would fail because of data loss.
Data loss is a fundamental, widespread problem in computing.  In a single year, 25% of PC users will lose their data.  Furthermore, 100% of all data storage technologies, ranging from magnetic tapes to hard drives to solid state storage, will inevitably fail.[1]  Data loss is not only unavoidable, it is potentially devastating.  7 out of 10 small businesses that experience major data loss go out of business in a year.[1]  Moreover, the U.S. loses an estimated $18.2 Billion every year due to data loss.[2]  Almost every industry relies on accurately storing and accessing information, whether this be in the form of financial archives, software developmental codes, customer data, order records, etc.  Without backups, which are systems for duplicating one’s data and storing it in another place, most industries would fail because of data loss.

  1. http://www.imagineiti.com/backup/biggest-backup-mistake/
  2. https://gbr.pepperdine.edu/2010/08/the-cost-of-lost-data/

#Problem

Backup systems have difficulty providing:
  - Data ownership
  - Privacy
  - System reliability
  - Ease of use



#Previous Solutions

 - Cloud backup
  - Ownership
  - Privacy

 - Enterprise backup
  - Difficult to maintain
  - Not cost effective
  - Reliability

 - Personal backup
  - Reliability

There a number of previous solutions to the data loss problem which can be separated into three categories: cloud backup, enterprise backup, and personal backup. Cloud backup is a service such as Dropbox and Google Drive in which users upload files that are usually stored in a company’s data center. Enterprise backup is a solution often used in corporate environments in which specialized backup software is deployed to on premise servers responsible for continually backing up the files of all the computers in their local network. Personal backup is then the solution used by diligent individual users which involves regularly saving their files to external storage devices or media. However each of these solutions has a number of flaws. With cloud backup, often there is a legal issue in that the company offering the service owns the data that is backed up. There is also the privacy issue that all of the user’s data is located on the computers of this company and they have no control over what the company chooses to do with it. Enterprise backup can be difficult to maintain, is often not cost effective, and isn’t as reliable as it should be. Personal backup has the main issue of not being very reliable, as it all depends on the ability of a single user to correctly backup the data and ensure the storage device or medium is properly and securely stored.

#Solution
  - Dedicated storage solutions installed in each network
  - Each backup system stores foreign and local backups
  - Data is distributed as widely as the system is installed
  - Foreign backups are entirely private

Our backup system will redundancy and wide geographic distribution to create greater reliability. We imagine at least one storage system per network. These storage systems will be interconnected, allowing them to share data. Shared data will be made private through encryption. The data will be distributed as widely as the networks using these devices, encouraging hardware redundancy. 