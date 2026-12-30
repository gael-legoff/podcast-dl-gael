# [podcast-dl-gael](https://snapcraft.io/podcast-dl-gael)

A simple script to download videos/podcasts from YouTube or RSS feeds.

Behind the scene it uses [yt-dlp](https://github.com/yt-dlp/yt-dlp), [deno](https://deno.com/) and Python's feedparser.


### Connect the home interface to download files to the home directory (optional)
```
sudo snap connect podcast-dl-gael:home
```


### YouTube videos (or any other services supported by yt-dlp)

* List your YouTube video or playlist URLs here (one URL per line)
```
sudo vi /var/snap/podcast-dl-gael/common/podcast-dl/youtube-dl.conf.d/youtube-dl.url

# Jay Swanson
https://www.youtube.com/user/Cadelfwch/videos

# SmarterEveryDay
https://www.youtube.com/user/destinws2/videos
```

* Configure yt-dlp here
```
sudo vi /var/snap/podcast-dl-gael/common/podcast-dl/youtube-dl.conf.d/youtube-dl.conf
```


### RSS feeds

* List your RSS feeds here (one RSS feed per line)
```
sudo vi /var/snap/podcast-dl-gael/common/podcast-dl/rss-dl.conf.d/rss-dl.url

# Format: URL [DIRECTORY]
# The optional DIRECTORY allows you to the save your files in a specific directory

# Late Night Linux - All Episodes Feed
https://latenightlinux.com/feeds/ /root/storage/podcasts/LateNightLinux
```


### Scheduled downloads

* By default, new files are downloaded here everyday at 6am
```
ls -lh /var/snap/podcast-dl-gael/common/podcast-dl/podcasts/
```


### Manually scheduling or downloading files

To download files at a different time, use a systemd timer (or equivalent) to run this command

```
sudo podcast-dl-gael.download-now
```

This command can also be run from the command line to download files manually.


### Skip YouTube videos

To mark videos as already downloaded, run the youtube-dl-skip-download command.
Depending on the number of videos, this could take a long time.

If you don't want to watch (again) the 1300+ first vlogs of Jay Swanson but would like to download the future ones, run this command 

```
sudo podcast-dl-gael.youtube-dl-skip-download https://www.youtube.com/user/Cadelfwch/videos
```


### Skip RSS feeds

To mark RSS feeds as already downloaded, run the rss-skip-download command.

If you don't want to listen (again) to all the Late Night Linux shows but would like to download the future ones, run this command 

```
sudo podcast-dl-gael.rss-skip-download https://latenightlinux.com/feeds/
```


### Revisions

**2026-12-30**
* New build to resolve USN-9929-1
* Deno has been updated to v2.9.10

**2026-12-20**
* New build to resolve USN-9811-1/USN-9842-1/USN-9886-1
* Deno has been updated to v2.9.9

**2026-12-05**
* New build to resolve CVE-2026-96675/USN-9462-1

**2026-11-28**
* New build to resolve CVE-2026-59846/CVE-2026-59848/USN-9187-1
* yt-dlp has been updated to v2026.11.23
* Deno has been updated to v2.9.8

**2026-10-17**
* New build to resolve USN-8913-1/USN-8926-1/USN-8932-1

**2026-10-10**
* New build to resolve USN-8891-1/USN-8910-1

**2026-09-28**
* New build to resolve CVE-2026-25645/USN-8825-1

**2026-09-27**
* New build to resolve USN-8820-1

**2026-09-23**
* New build to resolve CVE-2026-74860/CVE-2026-86140/USN-8787-1
* Deno has been updated to v2.9.7

**2026-09-12**
* New build to resolve USN-8699-1/USN-8724-1
* Deno has been updated to v2.9.6

**2026-08-26**
* New build to resolve CVE-2026-8932/USN-8670-1

**2026-08-22**
* New build to resolve CVE-2026-11856/USN-8651-1/USN-8543-2
* Deno has been updated to v2.9.5

**2026-07-25**
* New build to resolve CVE-2026-15146/USN-8572-1
* Deno has been updated to v2.9.4

**2026-07-16**
* New build to resolve USN-8538-1/USN-8543-1/USN-8549-1
* Deno has been updated to v2.9.3

**2026-07-11**
* New build to resolve USN-8525-1
* Deno has been updated to v2.9.2

**2026-07-03**
* New build to resolve CVE-2026-58055/USN-8495-1/USN-8487-1
* Deno has been updated to v2.9.1

**2026-07-01**
* New build to resolve CVE-2026-6653/USN-8456-1

**2026-06-28**
* Adding extensions to filenames for the RSS feeds
* Deno has been updated to v2.9.0

**2026-06-18**
* New build to resolve USN-8427-1/USN-8437-1/USN-8444-1
* Deno has been updated to v2.8.3

**2026-06-06**
* New build to resolve CVE-2026-44431/CVE-2026-44432/USN-8379-1
* Deno has been updated to v2.8.2

**2026-05-31**
* New build to resolve CVE-2026-42046/USN-8318-1
* Deno has been updated to v2.8.1

**2026-05-08**
* New build to resolve CVE-2026-7168/CVE-2026-6429/CVE-2026-6276/CVE-2026-6253/CVE-2026-5773/CVE-2026-5545/CVE-2026-4873/USN-8227-1
* New build to resolve CVE-2026-27135/USN-8233-1
* New build to resolve CVE-2026-6192/USN-8252-1

**2026-04-30**
* New build to resolve CVE-2026-41254/USN-8209-1
* Deno has been updated to v2.7.14

**2026-04-11**
* New build to resolve CVE-2026-5201/USN-8156-1
* Deno has been updated to v2.7.12

**2026-03-25**
* New build to resolve CVE-2025-61143/CVE-2025-61144/USN-8113-1

**2026-03-19**
* New build to resolve CVE-2025-0167/CVE-2026-1965/CVE-2026-3783/CVE-2026-3784/CVE-2026-3805/CVE-2026-3731/USN-8084-1/USN-8093-1
* Deno has been updated to v2.7.7

**2026-02-26**
* New build to resolve CVE-2025-10148/CVE-2025-14017/CVE-2025-14524/CVE-2025-14819/CVE-2025-15079/CVE-2025-15224/USN-8062-1
* Deno has been updated to v2.7.1

**2026-02-21**
* New build to resolve CVE-2025-8277/CVE-2026-0964/CVE-2026-0965/CVE-2026-0966/CVE-2026-0967/CVE-2026-0968/CVE-2026-2447/USN-8051-1/USN-8053-1

**2026-02-18**
* New build to resolve CVE-2026-25068/USN-8044-1
* Deno has been updated to v2.6.10

**2026-01-24**
* New build to resolve CVE-2025-8732/CVE-2026-0989/CVE-2026-0990/CVE-2026-0992/USN-7974-1
* Deno has been updated to v2.6.6

**2026-01-14**
* New build to resolve USN-7927-3

**2026-01-13**
* New build to resolve CVE-2026-21441/USN-7955-1/USN-7927-2

**2026-01-09**
* New build to resolve CVE-2025-69277/USN-7949-1

**2026-01-08**
* New build to resolve CVE-2022-0856/USN-7943-1
* Deno has been updated to v2.6.4

**2025-12-13**
* New build to resolve CVE-2025-66418/CVE-2025-66471/USN-7927-1

**2025-11-19**
* Updated to v3.5
* Changed install and upgrade logic
* yt-dlp v2025.11.12
* Now includes deno (https://deno.com/) for reliable YouTube downloads
* Deno is NOT available on armhf

**2025-11-01**
* New build to resolve CVE-2025-7425/USN-7852-1

**2025-10-02**
* New build to resolve CVE-2025-8961/CVE-2025-9165/CVE-2025-9900/USN-7783-1

**2025-09-23**
* New build to resolve CVE-2025-50952/USN-7757-1

**2025-09-16**
* New build to resolve CVE-2025-9714/USN-7743-1

**2025-08-21**
* New build to resolve CVE-2025-6021/CVE-2025-6170/CVE-2025-49794/CVE-2025-49796/USN-7694-1

**2025-07-23**
* New build to resolve CVE-2025-6199/CVE-2025-7345/USN-7662-1

**2025-07-17**
* New build to resolve CVE-2023-0645/CVE-2023-35790/CVE-2024-11403/CVE-2024-11498/USN-7637-1

**2025-07-08**
* New build to resolve CVE-2025-4877/CVE-2025-4878/CVE-2025-5318/CVE-2025-5449/USN-7619-1

**2025-06-27**
* New build to resolve CVE-2025-50181/CVE-2025-50182/USN-7599-1

**2025-06-20**
* Ship yt-dlp instead of downloading it from GitHub (this will prevent some weird corrupted installs)
* New build to resolve CVE-2023-32681/CVE-2024-47081/USN-7568-1

**2025-04-30**
* Improve python code
* Stop creating target directories when there is nothing to download
* New build to resolve CVE-2025-32414/CVE-2025-32415/USN-7467-1

**2025-03-12**
* New build to resolve CVE-2024-11053/CVE-2024-56826/CVE-2024-56827/CVE-2024-34459/CVE-2022-49043/CVE-2024-50612/CVE-2025-24928/CVE-2025-27113/CVE-2024-34459/CVE-2024-56171/USN-7162-1/USN-7223-1/USN-7240-1/USN-7267-2/USN-7302-1

**2024-12-07**
* Properly convert restricted UNIX and Windows characters in filenames with their unicode equivalents
* It will also help on Android when the exposed filesystem is FAT-like
* Update default yt-dlp to the latest version

**2024-11-06**
* podcast-dl-gael will now use core24 as most users are on Ubuntu 24.04

**2024-10-05**
* Add a fake user agent to workaround annoying podcast hosting sites (I'm looking at you podcastics.com)

**2024-09-21**
* Bundle ffmpeg, it was previously dropped by mistake
* Fix defaults for yt-dlp
* Fix logic

**2024-09-17**
* New build to resolve CVE-2024-8096/USN-7012-1

**2024-08-06**
* New build to resolve CVE-2024-7264/USN-6944-1

**2024-05-22**
* New build to resolve CVE-2024-3651/USN-6780-1

**2024-04-26**
* New build to resolve CVE-2024-28182/USN-6754-1

**2024-03-28**
* New build to resolve CVE-2024-2398/USN-6718-1

**2024-01-31**
* New build to resolve CVE-2023-2953/USN-6616-1

**2023-10-12**
* New build to resolve CVE-2023-38545/CVE-2023-38546/USN-6429-1

**2023-10-07**
* Back to stable releases of yt-dlp

**2023-09-06**
* v3.0 available on amd64, arm64 & armhf
* yt-dlp updated to nightly to workaround [Unable to extract initial state](https://github.com/yt-dlp/yt-dlp/issues/7624)
* New commands (youtube-dl-skip-download & rss-skip-download) to skip videos or RSS feeds
* Manual scheduling of downloads using the download-now command

**2023-08-16**
* New build to resolve CVE-2022-48281/CVE-2023-2908/CVE-2023-3316/CVE-2023-3618/CVE-2023-25433/CVE-2023-26965/CVE-2023-26966/CVE-2023-38288/CVE-2023-38289/USN-6290-1

**2023-08-02**
* New build to resolve CVE-2023-38633/USN-6266-1

**2023-07-20**
* New build to resolve CVE-2023-28321/CVE-2023-28322/CVE-2023-32001/USN-6237-1

**2023-07-06**
* yt-dlp updated to v2023.07.06
* Fixes CVE-2023-35934

**2023-06-21**
* yt-dlp updated to v2023.06.21

**2023-06-16**
* New build to resolve CVE-2023-3138/USN-6168-1

**2023-06-06**
* New build to resolve CVE-2023-1667/CVE-2023-2283/USN-6138-1
* yt-dlp updated to v2023.03.04

**2023-05-17**
* New build to resolve CVE-2023-1999/USN-6078-1

**2023-05-10**
* New build to resolve CVE-2023-2004/USN-6062-1

**2023-04-20**
* New build to resolve CVE-2023-29469/CVE-2023-28484/USN-6028-1

**2023-03-21**
* New build to resolve CVE-2023-27533/CVE-2023-27534/CVE-2023-27535/CVE-2023-27536/CVE-2023-27538/USN-5964-1

**2023-03-07**
* New build to resolve CVE-2023-0802/CVE-2023-0796/CVE-2023-0803/CVE-2023-0799/CVE-2023-0800/CVE-2023-0801/CVE-2023-0798/CVE-2023-0795/CVE-2023-0797/CVE-2023-0804/USN-5923-1

**2023-02-28**
* New build to resolve CVE-2023-23914/CVE-2023-23915/CVE-2023-23916/USN-5891-1
* FFmpeg has been provided to allow transcoding

**2023-02-23**
* Moving away from youtube-dl to yt-dlp following https://github.com/ytdl-org/youtube-dl/issues/31530
* FFmpeg is not provided yet
* This may break your config, ajust /var/snap/podcast-dl-gael/common/podcast-dl/youtube-dl.conf.d/youtube-dl.conf accordingly

**2023-02-09**
* New build to resolve CVE-2022-45142/USN-5849-1

**2023-01-13**
* New build to resolve CVE-2021-44758/CVE-2022-3437/CVE-2022-42898/CVE-2022-44640/USN-5800-1

**2023-01-06**
* New build to resolve CVE-2022-43552/USN-5788-1

**2022-12-08**
* New build to resolve CVE-2022-41916/USN-5766-1

**2022-10-27**
* New build to resolve CVE-2022-32221/USN-5702-1

**2022-10-14**
* New build to resolve CVE-2021-3671/CVE-2022-3116/USN-5675-1

**2022-09-02**
* New build to resolve CVE-2022-35252/USN-5587-1

**2022-06-28**
* New build to resolve CVE-2022-32205/CVE-2022-32206/CVE-2022-32207/CVE-2022-32208/USN-5495-1

**2022-05-18**
* New build to resolve CVE-2022-29155/USN-5424-1

**2022-05-12**
* New build to resolve CVE-2022-27780/CVE-2022-27781/CVE-2022-27782/USN-5412-1

**2022-04-29**
* New build to resolve CVE-2022-22576/CVE-2022-27774/CVE-2022-27775/CVE-2022-27776/USN-5397-1

**2022-04-01**
* v2.0 available on amd64, arm64 & armhf
* Switched to Python's feedparser for reliability

**2022-02-23**
* New build to resolve CVE-2022-24407/USN-5301-1

**2021-09-16**
* New build to resolve CVE-2021-22947/CVE-2021-22945/CVE-2021-22946/USN-5079-1

**2021-08-27**
* New build to resolve CVE-2021-3634/USN-5053-1

**2021-07-23**
* New build to resolve CVE-2021-22898/CVE-2021-22924/CVE-2021-22925/USN-5021-1

**2021-04-14**
* New build to resolve CVE-2021-20305/USN-4906-1

**2021-04-01**
* New build to resolve CVE-2021-22876/CVE-2021-22890/USN-4898-1

**2021-03-26**
* New build to resolve CVE-2021-3449/USN-4891-1

**2021-03-20**
* Initial release

