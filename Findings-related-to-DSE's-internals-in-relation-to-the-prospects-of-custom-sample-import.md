**Part 1 - Sample banks**

I first noticed that most of the "Coarse Tune" (tuning of samples in semitones) values inside of the main bank SWDL file was -7 when I first started building the loader for the file format. I didn't think much of it at the time and just assumed it was a difference between the MIDI standard and the DSE standard and it was just an automatic conversion or something similar to that, and since it seemed to not affect much of what I was doing at the time. However, the problems started appearing once I had finished the MIDI converter and was now working on custom sound banks.

**Part 2 - The Problems**

SF2 files contain samples in the form of 16-bit PCM. DSE technically supports that, but 16-bit PCM is **massive!** By massive, I mean a single sample of a marimba can be 346 kB massive. (See all the way below for a quick tangent on this specific subject)

So, in order to get custom samples into the game, every kind of compression accessible to us must be used. There are two main ones in this case:
- Change the codec
- Sample-rate reduction

The ADPCM encoding is straightforward, but implementation itself inside of DSE is somewhat peculiar, and so I will include another quick tangent at the bottom about that! However, the bulk of this will be to describe the second one in depth.

**Part 3 - A strange problem**

The sample rate reduction part is fairly straightforward, but requires a bit of contextual information.
A higher pitch is due to a faster oscillating wave, and vice versa for a lower pitch. Thus, changing the sample rate is a common and extremely simple way to change the pitch of a file. However, sample rate conversion, without modifying the original sound in any noticeable ways, means that the job of a resampler is a bit harder: it has to maintain the same pitch and try to recreate the same wave with fewer samples to work with. It's easy for artifacts to appear and aliasing to happen, so to do it transparently is a topic still hotly debated within the music dsp community, but r8brain by Voxengo is widely accepted as one of the best free and open-source libraries for the task, and so I have used it to do the sample rate conversion. What's important to note now, is that r8brain *does not change the pitch of the sample file that it receives*.

So with all the relevant data extracted from the sf2 format, it was now time to test the code. I actually manually checked over the swd.xml file too just to see if there were any fundamental errors in the conversion process, and I was pretty happy to see that the rootkey parameters were all set correctly, and the ctune's were correctly set to -7. After this, I packed all the files into the nds rom, and, ah no the pitch of alll the instruments were **all wrong**.

**Part 4 - Why???**

After checking over the `swd.xml` file once again, I confirmed that all the samples had the correct sample rates assigned to them. If it were any different from the samples' original values it would have been a massive red flag, but surprisingly, all the values were what they were supposed to be. So, going back the pipeline, it was necessary to check every stage to see if anything was wrong.

*SF2 => Memory:* Correctly read based on the SF2 format specifications. Vagueness of certain units (such as what the index of sample start meant, byte or i16) were assessed, but it wasn't the issue.

*Memory => Resampler:* While r8brain is not supposed to change the pitch of the samples, this step had to be checked. Maybe I mistakenly sent a wrong parameter to it which caused it to malfunction? Adding a quick section to write the contents of the output to a wave file showed that this was not the issue.

*Resampler => ADPCM:* The other major culprit. Assessment of this step led to the later mentioned quick tangent, but besides that, nothing really stood out here.

With all those places checked, there was only one place where the issue could have happened, and that was inside DSE (although I didn't realize the extent of the issue at the time). Think I probably stared at a dozen `swd.xml` files for hours, but no matter how hard I looked everything seemed fairly reasonable. The ids for the samples were unused ids, ftune could just be the composer's custom choice, and ctune is -7 for soo many files that it appears to be just an implementation detail. Volume/pan can't be the culprit, and after looking into smplfmt and ADPCM, that wasn't the issue either. So whyy was it playing back at a different pitchhhh!? The first major clue came sometime later, when I was fiddling around with the export parameters to see what happened. The most glaring thing was that changing the output sample rate of the resampler would affect the pitch, sometime changing it by more than a 7th or 8th in musical intervals, and although as we established before, the resampler does not change pitch, even if the samples itself are correct if the files are *played back* at a higher or lower sample rate, the same issue will appear. The second key, and the biggest clue of all to the internal workings of DSE in its sound output process is that by looking at `bgm.swd.xml` and looking specifically at samples that are *not* at the usual sample rates of around `22050`, instead looking for samples with unusual sample rates. You'll quickly see that **`ctune` finally deviates from the -7 value.** This is very interesting! It shows that perhaps DSE adjusts these samples to account for the unusual sample rates by baking it directly into the swd file using these tune parameters instead of doing it at runtime automatically. However, the final thing that fully confirms this, is that even more amazingly whenever a sample has a specific sample rate, the corresponding frequency adjustment in cents is **always the same.**

This 100% correlation means that these frequency adjustment values are almost definitely automatically generated by the original DSE editor software. But what exactly is it adjusting for? Why does it need adjusting at all? For that we need to look at the NDS's capabilities and the usual architecture of sound software.

**Part 5 - A hypothesis**

The NDS's audio systems have been analyzed quite a bit by many people, and we can find out pretty quickly that the NDS does not have the usual sample rate of 44100Hz or even 22050Hz. According to an analysis post written by Wenting (https://www.zephray.me/post/nds_3ds_sound_quality/), the reason for this is that the NDS audio system's sample rate is divided down from the clock speed of the CPU, giving an approximate audio sample rate of 32728.5Hz. While the sample rate is unusual, the principles of sound playback through a computer is mostly the same though, in that whatever the sound device's sample rate is, as the synthesizer or browser or etc, it is the application's job to send samples to the device at that sample rate. Usually this is hidden by software automatically doing the sample rate conversion internally, and for samplers, this is done along with the pitch conversion process. However the consequences of not doing this is clear, which is the file coming out the other end through the speakers at a completely different pitch. **From what we know about the `ctune` values, it's clear now that DSE bakes in the sample rate pitch adjustment into the `swdl` files themselves!** Which means that we need to figure out exactly how to do that ourselves in order to maintain a consistent pitch, and based on knowing that the NDS's audio system's internal sample rate is the unusual 32728.5Hz, I'd hazard a guess that that's exactly the sample rate we need to be aiming for. ;)

**Part 6 - Analyzing what we have**

We need to actually confirm that all of this is true though, and for that, it's time for some data analysis. First some context on what this calculation should ideally be:

`ftune` is in cents, which is a logarithmic unit along with `ctune` which is in semitones. Semitones and tones are based upon the fact that we humans find notes with simple ratios between their frequencies pleasing, and the most pleasing interval is the octave, which is 1:2, meaning the frequency of one note is exactly twice that of the other. Thus, semitones were designed around the octave, with one octave having a frequency ratio of 2 and a semitone thus having a frequency ratio of 2^(1/12). Cents are smaller divisions of semitones, dividing semitones further into 100 cents, and thus the formula for cents is 2^(1/1200). Notice that multiplying the ratios of 1200 cents together gives us (2^(1/1200))^1200 which is just 2, so there are 1200 cents in an octave. With this in mind, the idea with changing the pitch of the sample beforehand in order for it to be played back by the audio device later correctly is straightforward. For example if a 22050Hz file is played back and sent sample by sample to a 44100Hz device, then the file will be an octave above in pitch because its being played twice as fast as it should be, and so the corresponding adjustment would be to lower the pitch by an octave first. In terms of the actual math, this would be how you do it:
```ratio = file_sample_rate / 44100Hz (ratio of the musical interval to transpose the audio file by in order to counteract the change during playback)
cents = 1200 * log2(ratio)
```
So this would be the *ideal* mathematically clean way of doing this. Visualizing this with a graph:

<img src="https://github.com/adakite1/dse/assets/88466388/77659db7-7916-480f-b0b8-470997230868" height="400vw">

Remembering how each unique sample rate value used in the main bank file always has one unique corresponding frequency shift applied with it in its `ctune` and `ftune` values, we can then convert those into cents as well by doing `ftune + ctune * 12` and plot those so we can see if our theory is correct! So let's see...

<img src="https://github.com/adakite1/dse/assets/88466388/eca60b19-e5d5-4221-ac15-0dcd8a167b37" height="400vw">

Yikes! It's almost a perfect match, but we need to keep in mind the scale of this graph. The left side is adjustments in cents, and it ranges all the way from around -2700 cents to 800 cents! That's a very wide range! And in fact if you look at the individual data points, they are pretty commonly 2 or 3 semitones apart from the raw data of the predefined frequency adjustments we extracted from the main bank's file, and indeed, I did a lot of tests with this adjustment put in place, and it sounds wrong too if you play a file with it for pretty much every sample rate you put in. **Small variations here can change the sound completely.** *But,*, we're getting close! The rest of the difference is most likely due to implementation details and other specifics relating to how the audio system works internally, and so to model that, it would be a great next step to try to fit a custom logarithmic line through the raw data to estimate what the pitch shifting required specifically on the NDS and inside of DSE is. We can do this with scipy, and here's what we get:

<img src="https://github.com/adakite1/dse/assets/88466388/1a0b189c-8ca3-46c8-9818-1976f2f108dc" height="400vw">

Very nice! A much cleaner fit. Doing the same listening tests again with a bunch of sample rates selected, here are some of the observations:
```
8000 => on point
11281 => on point
14000 => slightly sharp maybe?
16000 => 1 semitone up
18000 => 1 semitone up
20000 => 1 semitone up
```

This was the first big breakthrough, as finally at 8000Hz sample rate the pitch is spot on! The deviation starts at around 14000Hz where the playback now tends somewhat sharp, and by around 16000Hz the shift becomes undoutably a semitone. The shift then stops going up so fast, and even at 20000Hz, the shift is around 1 semitone up from the actual pitch. So, in effect, we just need a curve that's somewhat flatter than our matched curve in a way that its identical to the matched curve for the lower sample rates, but pitches down more substantially (by around 1 semitone) as the sample rates get higher. Well, notice what happens when we shift the original ideal curve down by a semitone...

<img src="https://github.com/adakite1/dse/assets/88466388/bf7ff40b-8a94-4aec-a658-34097ba3c6a5" height="400vw">

It's exactly the curve we need! And there you have it, the DSE pitch adjustments curve for a sample of any given frequency. Doing listening tests with both the 8000Hz samples and the 20000Hz samples gives largely identical results.

It's a bit surprising then that the final curve that gives the best results deviates so much from some of the original data points we had! I also wondered what those original data points sounded like, so here are the results from a short listening test I did with them:
```
8000 => 1 semitone up
11025 => 1 semitone up
11031 => 2 semitones up
11069 => 1 semitone up
11281 => 1 semitone below
```

As you can see it doesn't hit the target very often, and in fact bounces a bit between being too high in pitch and being too low in pitch. If I had to guess, maybe these values were done manually by ear? It would explain the scatteredness of the values. If it were done automatically, it would likely fit the curve a lot better.

In relation to why the ideal sample correction curve had to be shifted down a semitone though, I'm still not quite sure although I have ideas floating around in my head; but that's a question for another day.

*The code used to perform the best-fit, as well as draw the graphs:* https://drive.google.com/file/d/1XMBq9SPFT8_zq3EmU_xgEiCDNqKFxsuY/view?usp=sharing<br/>
*Initial guess used for the best-fit:* https://www.desmos.com/calculator/blhgntno3k

**Quick tangent about memory usage of DSE:**<br/>
Surprisingly I am able to load at least one of these massive marimba samples into memory, but the second one is where it crashes. When it first crashed I was admittedly feeling somewhat pained, as I had no idea what had gone wrong, but thankfully after a ton of running various nds file variations inside no$gba, it appears that the error occurs inside `MemLocateSet` called from `PlayBgm`, where, if the sample size is massive (such as 2 huge 16-bit PCM marimba samples), instead of going all the way through with the routine, the code goes to a critical error section which repeats indefinitely (documented in https://github.com/UsernameFodder/pmdsky-debug/tree/master). It should be noted that **adding these samples into the main sample bank does not cause any issues.** Only when a track's SWDL file specifically refers to the sample inside of the wavi chunk is when the `MemLocateSet` is called with a huge byte request, then crashing the game. There's no need for anything to be inside `prgi` for the crash to happen though.

**Quick tangent about the ADPCM implementation used in DSE:**<br/>
ADPCM uses a chunked format for storing samples, in a way that each chunk is itself decodable. However, one thing of note immediately with DSE's implementation of ADPCM, is that there's nowhere to tell the engine what the chunk size is! This could mean that it has a fixed chunk size, or it could mean that it just doesn't use chunks. A quick test with one single huge chunk shows us that it works still, which implies that the latter is the case, and as long as it works its good, but it could be good to verify sometime in the future.