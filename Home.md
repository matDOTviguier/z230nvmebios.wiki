      \\
       \\_
       ( _\
       / \__
      / _/`"`
     {\  )_
       `"""`
---
# Disclaimer

**Yes**, **you can** brick your workstation. If you _follow_ the white rabbit, you can aslo achieve your goal.  
Note : All the linkhs to HP points to **be-fr**. _Feel free to adapt_.

## The part of the documentation reserved for idiots.

1. You need an **HP Z230 Small Form Factor Workstation**
2. You have to update it's BIOS to **L51 v01.63**, dated _4/22/2020_
    - HP Driver [01.63 Rev.A](https://support.hp.com/be-fr/drivers/swdetails/hp-z230-small-form-factor-workstation/5367813/swItemId/wk-250642-1)
    - also [linked into](https://github.com/matDOTviguier/z230nvmebios/blob/3a09c36c39ecae0f7c8101eeac12e44248acffe0/sp103745.exe) the repo. via _sp103745.exe_

## The part of the documentation reserved for computer superheroes.

3. Of course, since the motherboard of this workstation doesn't have a native M.2 port, you'll need to get an [adapter](https://www.amazon.co.uk/Multibao-PCIe-Adapter-Interface-Speed/dp/B08VRN6PJS/ref=sr_1_5?crid=V8X2A4MNRII3&dib=eyJ2IjoiMSJ9.g9epNgPhcAFFkDttj6d2rA9uGP72whUFfrO7lNsl5AYEwtVrDP8WXASbsv-aCty8FYQ1Xk0LIgwCrf1ME3eKKD1-HUwp-zrbw0_lfetfyfEObvqvtqgO9LYKRol05fV4CJXR2VZeHTe7hjNUHgSuD8B09kvIripsdV06LW5izXB6RdrTDeXXzYV1AlwNZ_GuEZ6iQMW9wjFb7J8LlOxS3Im6njsKqeOa5qygx4QyNjY.-oIQPtf1R6kZIYKcjFRvc9fLpt8e4wbi29Mq590B1PQ&dib_tag=se&keywords=pcie+nvme+adapter&qid=1715406202&sprefix=pcie+nvme%2Caps%2C84&sr=8-5). I chose to use a single-slot adapter for demonstration purposes, but it also works with different cards.

4. Of course, for those who have come this far, they will also understand that a key piece is missing from our puzzle: the NVMe M.2 SSD PCIe Gen3. Note that MZ-V8V250BW, MZ-V8V250BW & [MZ-V8V1T0BW](https://www.samsung.com/fr/memory-storage/nvme-ssd/980-1tb-nvme-pcie-gen-3-mz-v8v1t0bw/) has been tested, and work well.

5. Ah, you'll also need software bundled with a specific droplet system and an application to write directly into the BIOS memory.  
[Linked into](https://github.com/matDOTviguier/z230nvmebios/blob/0bddd100e725d6747f32a0de6bd90fb10e3f817a/WIN64.zip) the repo. via _WIN64.zip_.  
Well, I won't make the effort to write this documentation for Linux users, because we all know that people who use Linux are 🥇 computer geniuses 🥇 who speak and think in binary. I encourage you to search for this information on your favorite search engine; you'll see, it works perfectly !  

6. 💣 Unzip _WIN64.zip_ 💣, then run the following commands in an elevated command prompt (tested from _Win10_ & _Win11_):

```
.\fptw64.exe -A 0x910868 -L 0x5160 -D test.bin
```
and then,  
```
.\fptw64.exe -A 0x910868 -L 0x5160 -F test.bin
```

🦺 The above two commands are safe, just a test to see if you can write where needed !  
⁉️ Note that regarding my four personal modifications, I have consistently encountered an error at this stage, which indicates that the BIOS is well protected, which is perfectly normal. However, it has also happened that on the same series of hardware, for some of my colleagues in the refurbishment workshops, this has gone smoothly at this stage. That is why I maintain the documentation as it is. _Rabbit who has error_, jumps to 7.

7. Here come antoher hero : [deathbringer](https://www.techinferno.com/index.php?/profile/6976-deathbringer/). Boot the efi file and then, from the EFI GRUB 🐚 Shell 🐚  execute : 
 
```
setup_var 0x96 0x00
setup_var 0x97 0x00
setup_var 0x98 0x00
setup_var 0x99 0x00
setup_var 0x9a 0x00
```
8. Invoque the holly spell via `ctrl`+`alt`+`supp` 

9. Then, start up normally, or as normally as possible, while crossing your fingers and praying to any gods you can find quickly, I'm sure it'll work.

10. Now, give a little tap to the hellish Apocalypse red button of doom, just to see what happens. But don't worry, it's just to spice up the day. As always since November 20, 1985, spawn it via an elevated command prompt.

```
.\fptw64.exe -A 0x910868 -L 0x5160 -F NvmExpressDxe_4.ffs
```

11. Reboot, enter bios, load defaults.

12. Well, here you are, the maestro of motherboards, the ultimate hacker of printed circuits !