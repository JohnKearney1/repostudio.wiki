Many musicians, producers and sound engineers in particular, encounter the same problem when working with audio. They have a large collection of samples, loops and one shots that they have collected over years. These samples are often stored in a variety of different locations, formats and file types. This makes it difficult to find the right sample when you need it, and can lead to frustration and wasted time.  

In some roles, this frustration is amplified- for example; samplemakers are a subset of producers that create melodic samples to be re-interpreted for a host of derivative works. However, this means that a given piece of audio could be applicable to a wide variety of genres, styles and contexts. This is a powerful advantage for a samplemaker, but it also means that the sample may be applicable to a variety of contexts.  

Beyond that, when sending the same sample to multiple clients, it is important to be able to track different versions and recipients of the sample. The typical solution is simply to create copies of the sample into different folders, which unfortunately leads to a lot of wasted space and directory clutter.  

> Ex. I have a folder of 219 samples that I have produced since January of 2024 and a contact list of around 480 other producers who frequently use my samples. Each one of those 480 producers has recieved (multiple) different "buckets" of the samples i've produced. As such, it's nearly impossible to track who has heard what, if a derivative work has already been made with a given sample, and if that sample has been used in a commercial work.

Now, let's exaserbate the problem even more:

> Producers may use a single sample in different ways to compose different beats or works. This means, for every single sample I send out- I have the potential to recieve potentially *hundreds* of files back from different producers. This is a nightmare to manage, and it is not uncommon for me to have 20+ derivative works of a single sample, in addition to multiple versions of the original.

All vernacular of producers experience similar flavors of this problem. Whether you are a samplemaker, sound designer, studio engineer, or a studio manager, you have likely encountered the same problem.

## What is Repostudio?  

Repostudio aims to be an audio management and organizatial tool that takes after version control softwares like GitHub desktop. The basic idea is that you can create a "repository" of audio files, and then use that repository to track and manage the metadata, encodings, recipients, and locations of a bucket of files without having to actually create duplicates or do manual conversions. This solution takes a lot of legwork out of the process of managing audio files, and allows musicians to focus primarily on the music. 

> ![Creating a Repository](https://github.com/JohnKearney1/repostudio/blob/main/assets/Creating-Repo.gif?raw=true)
> Creating a repository in Repostudio


For example: 

- Have a client that needs synth-based pop samples in a specific format? No problem! Repostudio allows you to search embedded metadata, then convert, compress and bundle selected files into a single archive.  
- Need to scan your downloaded files to see if any contain portions of a specific sample? Repostudio will be able to automatically compare the audio fingerprints of all the files in your repository, and display a similarity map with confidence scores!

The idea with Repostudio is to store references to files in a database, in lieu of duplicating them to a static folder (which wastes space). Repo studio watches tracked directories or folders on the user's system, and updates a cache database anytime something changes with a file. This also means that any location accessible to the user as a directory or network address can be used within a repository, including cloud storage solutions like Google Drive, Dropbox, or OneDrive.  

> ![Editing Metadata](https://github.com/JohnKearney1/repostudio/blob/main/assets/Editing-Meta.gif?raw=true)
> Editing metadata in Repostudio with custom tags & using the built-in audio player

I've elected to use the Tauri framework for this project, which allows me to build a cross-platform desktop application using web technologies. This means that I can use the same codebase for two major operating systems (Windows, MacOS), and it will work on any system that supports Tauri (including android or linux, if I choose to build them). Furthermore, the rust backend is extremely memory efficient, which results in a very small executable size (`v0.1.6` < 6mb), and we don't deal with resource hogging problems that are common with Electron-based applications. More free space and memory means blazing fast performance, and a better experience for the user.

## This doesn't exist already?

**Plainly, no.**  

There are a *variety* of audio management tools out there, but none quite cater to the actual workflow of audio professionals. Most of the tools bottleneck clients into their ecosystem, and do not allow for the same level of local flexibility and file control that producers and audio professionals require.  

Even cursory searches for "audio version control", or "producer management software" yeild articles like [this one](https://www.sweetwater.com/sweetcare/articles/file-management-for-music-production/) that simply aim to help musicians learn how to organize a directory. This is a great start, but it does not address the actual problem of *managing* the files once they have a home.

[GitHub](https://GitHub.com) would be great, except it has a hard limit on the size of files you can upload. Even a single 50mb wav file is too large for GitHub to handle; let alone hundreds or thousands. It also lacks the conversion, compression, previewing or tagging tools that are necessary for a producer to be able to work with a variety of different file types. Also, bottlenecks users into familiarity with GitHub (not something musicians want to learn just to manage some files).

[Opus1.io](https://www.opus1.io/) and [Fons](https://fons.com/) are both great tools for managing audio files, but they are not designed for the specific needs of production based musicians. They are more focused on the management of music lessons, scheduling and payments. They lack the ability to deal with local files in any meaningful way.

[BeatStars](https://www.beatstars.com/) is a great platform for selling audio works, but does not deal with local file management in any way. It also acts as a bottleneck for the distribution of files.

## Expected Use Cases

- **Producers**: Create repositories of beats and samples, and use that repository to track and manage the metadata, encodings, recipients, and locations of a bucket of files without having to actually create duplicates or do manual conversions. Fingerprinting and similarity searching helps identify derivative works, and allows for the easy management of multiple versions of a single work.

- **Sound Designers**: Manage and track a variety of high-similarity files (ex. a folder of "snare" sound fx). View and understand the similarities between files by charting them on a 2d similarity map. Use the built-in audio player to preview files, and use the built-in conversion tools to convert files to different formats or compress them for composition in large projects (TV, Movies etc.).

- **Studio Managers**: Use a central computer to manage and track the files of multiple connected computers within a studio. Export and bundle files for clients who rent studio space and use the studio's equipment. Allows fast delivery of files to clients, and allows for the easy management of multiple versions of a single work.

## How far along is it?

As of now, It's a glorified metadata editor with some helpful search and organizational components. It generates and stores metadata, locations, and fingerprints for each file and each repository in a local database.  

> [`Release v1.0.6`](https://github.com/JohnKearney1/repostudio/releases/tag/v0.1.6)

At this time, it does not *do* anything with generated audio fingerprints, implement auto-mailing functions, bundling, or conversions.  

### What's done?

- Basic metadata generation and storage
- Live file location tracking and storage
- Basic audio fingerprint generation and storage
- Basic search and filter functions for metadata and custom tags
- Basic repository creation and management functions
- Automated build process for Tauri (Windows and OS X)
- UI for managing repositories and files
- Audio Player for previewing files
- Command handlers

### What's not done?

- Fingerprint similarity searching & mapping
- File conversion and compression functions
- Bundling and auto-mailing functions
- Automated testing
- Code signing and notarization for *either* OS
- Functional settings operations
- In-Application event logging and revision history
- File recipient tracking
- Auto-Updating
- Shared workspaces for multiple users (websocket servers / content lakes)

## My Background

My name is John Kearney, I'm a CS student and producer. I have been playing and studying music for well over a decade, and producing professionally since 2019. I am a billboard charting producer, Ivor Novello nominated composer, and member of the [BMI](https://www.bmi.com/) preformance rights organization. Additionally, I am a signed vendor with a variety of labels including [Warner Music](https://www.warner.com/), [Sony Music](https://www.sonymusic.com/), [Universal Music](https://www.universalmusic.com/), [Atlantic Records](https://www.atlanticrecords.com/), [Columbia Records](https://www.columbiarecords.com/), [Republic Records](https://www.republicrecords.com/) and [Warner Chappell Music](https://www.warnerchappell.com/). 

I have been under production management at Goodbiz MGMT for two years, and primarily work to create samples that are used in derivative works for TV and film (SYNC placements) and directly with artists in the Rap, R&B, Jazz and Pop genres. 

I have a background in computer science, and have been programming as a hobby for ~8 years. I am largely self-taught, and have worked on a eccentric collection of projects including web applications, fiduciary tools, and many more. I began this project for selfish reasons (I need to use it) but believe it could be useful to a host of other producers and musicians.

I am currently working on this project in my spare time, and am hoping to have a functional version of the software with at least 50% test coverage by the end of 2025.

- [Production Credits (Incomplete)](https://genius.com/artists/John-kearney)  
- [Website](https://www.kearneyjohn.com/)