#Background

Data loss is a fundamental, widespread problem in computing.  In a single year, 25% of PC users will lose their data.  Furthermore, 100% of all data storage technologies, ranging from magnetic tapes to hard drives to solid state storage, will inevitably fail.[2]  Data loss is not only unavoidable, it is potentially devastating.  7 out of 10 small businesses that experience major data loss go out of business in a year.[2]  Moreover, the U.S. loses an estimated $18.2 Billion every year due to data loss.[3]  Almost every industry relies on accurately storing and accessing information, whether this be in the form of financial archives, software developmental codes, customer data, order records, etc.  Without backups, which are systems for duplicating one’s data and storing it in another place, most industries would fail because of data loss.

  1. http://thenextweb.com/media/2012/05/21/how-pixars-toy-story-2-was-deleted-twice-once-by-technology-and-again-for-its-own-good/
  2. http://www.imagineiti.com/backup/biggest-backup-mistake/
  3. https://gbr.pepperdine.edu/2010/08/the-cost-of-lost-data/

#Problem

There are a number of current solutions to the data loss problem; however, we observe that all of them suffer problems with either privacy, accessibility, resilience, or a combination of all three.  The current solutions can be separated into two general categories: cloud backup and personal backup. Cloud backup is a service such as Dropbox and Google Drive in which users upload files that are usually stored in a company’s data center.  With this type of service, there is a privacy issue in that all of the user's data is located on the computers of this company and they have no control over what the company chooses to do with it.  In addition, these services may go down from time to time, rendering your backups inaccessible.  Personal backup, on the other hand, is the solution used by diligent individual users which involves regularly saving their files to an external storage device or media.  While this addresses the privacy issue, the system is not resilient, since if the external storage device ever fails, all the backup data is lost.  In addition, accessibility to the data is always contingent on being able to access a single device.

#Solution

Our backup system will use redundancy and wide geographic distribution to create greater resiliency. We imagine at least one storage system per network. These storage systems will be interconnected, allowing them to share data. Shared data will be made private through encryption. The data will be distributed as widely as the networks using these devices, encouraging hardware redundancy. Regarding authenticity, we will not have access to the users' data, and each user's data will be only be accessible by the user who owns the data through encryption as mentioned above. 

#Problem

Backup systems have difficulty providing:
  - Data ownership
  - Privacy
  - System reliability
  - Ease of use

#Background

  - Backups are systems for duplicating one’s data and storing it in another place
  - Data loss is a fundamental, widespread problem of computing
  - 25% of PC users experience data loss every year
  - 100% of all data storage devices will fail [1]
  - Data loss can bring business and development to a halt: 7 out of 10 of small businesses that experience major data loss go out of business in a year [1]
  - Estimated $18.2 Billion Annual Data Loss Cost in U.S. [2]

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

#Solution
  - Dedicated storage solutions installed in each network
  - Each backup system stores foreign and local backups
  - Data is distributed as widely as the system is installed
  - Foreign backups are entirely private