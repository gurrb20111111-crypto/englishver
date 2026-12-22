# Recovering 500 GB from a 2 TB external HDD that Windows showed as RAW

*September 2026. English adaptation of my Korean blog post. The English version was condensed and translated with AI assistance and checked by me. The recovery itself was done by hand on the drive described below.*

> 📷 **Photos and screenshots from the actual work** (CrystalDiskInfo readings, the DMDE folder tree, the 12 KB/s transfer, and more) are in the original post, in Korean: **[blog.naver.com/useryim/224400569081](https://blog.naver.com/useryim/224400569081)**

**Summary.** A colleague's 2 TB external hard drive, holding several years of work files, stopped opening. Windows reported the volume as RAW and offered to format it. I read the drive's SMART data, concluded that the file system metadata was intact but sat near physically damaged sectors, and copied the data off read-only with DMDE. In the end I recovered about 500 GB, essentially everything on the drive, with folder structure and file names preserved. The work was done at the owner's request and with their consent. I did not open the contents of the files, and identifying details are removed here.

## 1. My first mistake: `chkdsk /f`

When Windows showed "You need to format the disk in drive D: before you can use it," I ran `chkdsk D: /f` out of habit from my time in military security operations, where it usually fixed unreadable media.

On a physically damaged disk this is the wrong first step. `/f` and `/r` write to the original to repair the file system. They rebuild structures from damaged metadata, and they keep hitting sectors that already fail to read.

I was describing the situation to an AI assistant while chkdsk ran, and it told me to stop at once. I stopped with Ctrl+C. I did not unplug the drive, because reconnecting causes another spin-up, the riskiest moment for a damaged disk. I also blocked the automatic chkdsk that Windows schedules for the next boot when a volume's dirty bit is set:

```
chkntfs /x D:
```

No real harm was done: chkdsk usually refuses to run on a RAW volume. But that was luck, not judgment: if Windows had seen a damaged NTFS volume instead, chkdsk would have rewritten metadata on top of about 1,600 bad sectors.

## 2. Deciding from numbers, not symptoms

"RAW" is a symptom, not a diagnosis. I read the SMART attributes with CrystalDiskInfo:

| ID | Attribute | Value | Reading |
|---|---|---|---|
| C5 | Current pending sectors | 1,600 | Read failures awaiting a verdict |
| C6 | Uncorrectable sectors | 0 | No permanent loss yet |
| 05 | Reallocated sectors | 0 | (see section 3) |
| C7 | UDMA CRC errors | 0 | Cable and USB bridge are fine |
| BF | G-sense / shock | 103 | History of impact |
| C2 | Temperature | 35 °C | Normal |

The zeros said as much as the non-zero values. C7 = 0 ruled out the cable, so the problem was the disk itself. C6 = 0 meant nothing was unrecoverable yet. C5 = 1,600 and BF = 103 pointed to physical damage after a drop. My hypothesis was that the MFT and other metadata sat in or near bad sectors, so Windows could not read them, while the data itself was still in place.

Pending sectors are only classified as soft or hard bad sectors when they are written to, and writing was exactly what I had to avoid. So I left them unclassified and worked around them.

## 3. Correcting the AI's reasoning

While interpreting SMART, the AI assistant said that "05 = 0 means spare sectors remain, so the outlook is good." That sounds plausible but is wrong. Reallocation is triggered by writes, so a disk handled read-only keeps 05 at 0 however many sectors are pending. 05 = 0 only meant "nothing has been written," and the real ground for optimism was C6 = 0. The correction came from a second AI review, and I switched the basis of the decision.

So far the brakes had worked in both directions: in section 1 the AI stopped my habit, and here I stopped the AI's reasoning.

## 4. Choosing a strategy

| Strategy | Method | Space needed |
|---|---|---|
| Full imaging | Clone the disk with ddrescue | Up to 2 TB (less with sparse files on exFAT/NTFS/ext4) |
| Partition imaging | Clone one partition | Partition size |
| File-level recovery | Read-only access, extract selected folders | Size of the data |

I had no spare storage, so I started with file-level recovery. I asked the owner for a destination drive and two rules: write nothing to the original, and do not plug it into other computers. A 4.5 TB drive arrived later.

## 5. The volume opened

In DMDE, "Open Volume" showed the full folder tree within seconds, without a full scan. The MFT, $Bitmap, $Boot, and directory indexes were intact, which confirmed the hypothesis from section 2. (Bulk directory recovery needs DMDE's Express license, in the 20,000 KRW range, far less than the 200,000 KRW quoted by a recovery service.)

## 6. Settings and mistakes

With default settings, each bad sector stalls the drive for tens of seconds. I set I/O retries and retry delay to 0, chose to always ignore I/O errors and not to wait when the device is not ready, and marked failed files as hidden so I could find them later.

I also made three mistakes along the way:

- **Recovering the recycle bin.** Selecting the whole tree made DMDE start with `$RECYCLE.BIN`, which cost hours.
- **One large video blocked everything.** I filtered to documents first (`*.hwp;*.hwpx;*.docx;*.pptx;*.xlsx;*.pdf`) and took the newest years first. I skipped hidden folders with random 12-character names, which were cloud-sync or archiver caches, not user folders.
- **Split folders after a restart.** Resuming created duplicate "(1)" folders. "Merge all" for folders and "Skip all" for existing files turned the run into a resume, since DMDE has no mapfile like ddrescue's.

## 7. When the drive disconnected

Mid-recovery the drive's LED went out and it disconnected. Before this happened I had already set a stopping rule: if the drive was not recognized after one careful reconnection, DIY recovery would end and the drive would go to a professional service without being powered on again. I stopped the recovery, closed DMDE, listened for clicking, left the drive unplugged for at least 10 minutes, and reconnected it to a different port. It was recognized again. I also turned off USB selective suspend, which can cut power to a drive that stops responding.

## 8. Measuring the drive after 33 hours

| Attribute | Start | After 33 h |
|---|---|---|
| C5 pending | 1,600 | 1,792 (+12%) |
| C6 uncorrectable | 0 | 0 |
| BF shock | 103 | 554 |
| Temperature | 35 °C | 45 °C |

Damage was not spreading fast and nothing had become unrecoverable, but the drive was vibrating and heating from repeated seeks, so I let it rest.

## 9. 12 KB/s was not a physical limit

Reads had settled at about 12 KB/s, and 27.2 GB of documents were out after 33 hours. Tuning DMDE, changing USB ports, writing to an SSD, and testing ddrescue made no difference. Both the AI and I concluded that 12 KB/s was the drive's physical limit.

That was wrong. Both drives had been plugged into adjacent USB ports on one desktop, copying HDD to HDD. I moved them to opposite sides of a laptop (likely separate host controllers) and copied in two stages, HDD to internal SSD to new HDD. Speed returned to normal immediately. Likely causes are shared controller queuing, reads waiting on slow writes, and bus power for two 2.5-inch drives. The bad regions were still slow, but the healthy regions had been crawling too because of the setup I had built.

| Where it went wrong | Who caught it |
|---|---|
| Habitual `chkdsk /f` | The AI caught me |
| "05 = 0 means good health" | I caught the AI |
| "12 KB/s is the physical limit" | Neither of us; a changed setup did |

The third one is the most dangerous, because we agreed and the explanation sounded right. The question to ask about a measurement is not only "what limit is this?" but "under what conditions was it measured?"

Because the bottleneck was the setup, I never needed ddrescue. For a badly damaged drive it is still the better tool. It copies all readable areas first and records bad areas in a mapfile to retry later, so the original can be shelved and all further work done on the image.

## Result

About 500 GB recovered, essentially all of the drive's contents, with folder structure and file names intact.

An earlier, similar case with a USB stick ended differently. There the metadata was gone, so I used file carving with PhotoRec. It recovered files by signature but lost file names and folder structure, and many Korean .hwp files were not recognized. The rule I took from comparing the two: parse the file system while its metadata is alive, and treat carving as the last resort.

## Lessons

- Diagnose before acting. I ran a command before reading SMART, which is the wrong order.
- Read measurements together with the conditions that produced them.
- Decide where to stop before an incident happens, not during it.
- Neither the AI nor I was reliable alone. Each caught errors the other missed, and once we were wrong together.
- A single copy is not a backup (3-2-1 rule), and a drive with SMART warnings should not be reused even for backups.
