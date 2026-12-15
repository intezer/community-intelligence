# Inside Sextortion Email Scams

> We analysed a large set of real sextortion emails: how they manipulate recipients, evade email security, and how $1.4M in crypto was paid.

- Source: https://research.intezer.com/blog/2026/12/sextortion-email-scams/
- Published: 2026-12-15
- Authors: [Ryan Robinson](https://research.intezer.com/authors/ryan/), [Joakim Kennedy](https://research.intezer.com/authors/joakim/)
- Tags: sextortion, phishing, social-engineering, cryptocurrency, botnet, phorpiex
- Attribution: Intezer's Research Team (Intezer Research, https://research.intezer.com/)


![Illustration of an open envelope holding a letter with a pixelated watching eye, labelled sextortion](images/cover.png)

## You are a P\*rvert\!

One morning I was checking my personal emails and a noticeably curious one landed in my inbox. It contains a short but threatening message. It comes with a rather forceful first line:

You have my attention…

The email goes on to explain that they have hacked my devices with the notorious mobile malware *Pegasus*, and with the collected information, accuses one of all sorts of moral impropriety. You would not wish one's peers to see this now would you?

We are in a dire situation indeed, but the super hacker has given us an out, maybe my reputation can be saved after all? For a small fee…

Any seasoned IT or security professionals will immediately recognise the ruse, this is the classic "sextortion" scam. A scam in which a threatening message is sent to recipients, claiming to have hacked the recipients' devices and obtained compromising videos. You may not already know, but you will learn in this report that these emails are usually sent to masses of recipients. The bluff is that the actor hopes the recipient believes that they have actually been compromised, and will pay the ransom amount to salvage their reputation. The amount of recipients is so large, that if even a fraction of the recipients pays the ransom, this can be quite a profitable endeavor.

These scams are not new, far from it. Extortion exists into antiquity. What makes this interesting is how the techniques have evolved into the modern digital age and artificial intelligence. It brings up a whole host of questions.

* How can extortion be performed with zero leverage?
* How do these messages bypass modern and AI cybersecurity products?
* How much money are these extortionists making?
* Any idea about where they come from?

To answer these questions, we set about collecting and verifying a vast dataset of sextortion emails and files, mostly recent. We found the following insights from the real data:

## Analysis of Manipulation

How does one manage to carry out an extortion when they hold absolutely none of the cards? As we know, they have not actually performed any hacking. What do they actually have to leverage? The threat actor must perform an immaculate bluff. It is called "Social Engineering" in a cyber context. We prefer to call it manipulation. The messages roughly contain the same major themes:

* An introduction and a claim of having hacked the recipient
* They have obtained some compromising material, and may share this with the recipients contacts and peers
* This can be avoided if they pay an extortion, primarily with cryptocurrency

Every one of those is a bluff, so each part needs some help to land. Looking across the emails we collected, the tricks fall into three groups: making the hack believable, making the consequences unbearable, and making sure the recipient doesn't stop to think.

They haven't hacked anything, so they have to borrow credibility from somewhere. First things first is to control the mental environment that you are viewing the email through. This leads to having a strong "opening" line, either in the subject or body of the email. Some examples:

* I've been scrutinizing you for a long time
* I've been following your actions for a while
* Last chance to clear your dues
* Your computer was hacked\!

Emails with an opening image create a strong first impression. In this case the email opens with an eye directed upon the reader.

The extortion attempts hugely rely on the recipient not understanding certain technical terms. The emails name real malware like Pegasus and Cobalt Strike, and talk about remote access trojans, keyloggers, and drivers that "refresh their signatures" to stay hidden from antivirus. To the layman, this sounds like someone who knows exactly what they're doing. To anyone in security it reads like a list of buzzwords that one would see in a cheesy hacker TV series. Below we see the threat actor leverage the reputation of Cobalt Strike to add weight to the email.

Some will even try to share links to [legitimate blogs](https://www.checkpoint.com/cyber-hub/threat-prevention/what-is-remote-access-trojan/) as a form of "educating" the recipient in cyber security jargon.

Some even suggest generic security advice on the way out, such as "change your passwords" to establish a form of legitimacy through feigned benevolence by offering a morsel of remediation.

Another manipulative (and long used) trick is the use of real personal information of the recipient. Such as a [password](https://krebsonsecurity.com/2018/07/sextortion-scam-uses-recipients-hacked-passwords/). Billions of credentials from old data breaches are freely available online, so the actor looks up the recipient's email address and drops one of their old passwords straight into the message. Seeing a password you recognise adds a lot more credibility to the bluff. In reality it only means you were caught up in a breach years ago.

Other pieces of personal information that have been used before are phone numbers and home addresses for American recipients. This information can be gathered through online data brokers and also used to make the extortion more believable by showing what is known about the recipient.

Another interesting method is to use the knowledge that one was in a public data breach as part of the bluff itself. In one case, the email states that they have found the user in a data breach.

One can cross reference the recipient email to see if they have indeed been in this breach. We checked with [haveibeenpwned.com](https://haveibeenpwned.com) and indeed this confirmed the user was in the breach.

It seems that threat actors are able to use data breaches in quite inventive ways. There is also a possibility that the services designed to help the public check for breaches are themselves being used by threat actors as a way of open source intelligence to gather information to manipulate people in scams. A possible interesting inversion of a service intended for good.

Quite a few emails will try to establish legitimacy by attempting to spoof the recipient's own address. Thus when the recipient reads the email, it does appear that they have had their account compromised. Many free email providers have no policy enforcement `"v=DMARC1; p=none` on spoofed emails. So even if there is an SPF fail, it can still come through to the recipient's inbox due to the DMARC policy. Most often into the junk folder. When these spoofed emails reach the inbox, they can have an interesting effect on the UI. In the case of Outlook, any email where the sender and recipient matches, even if spoofed, will show up as a "Note to self". Thus leading credibility to a hack, even if looking into the junk folder.

Some go a step further and pretend to be an authority, claiming to be the police. Often demand is not presented like an extortion attempt and more as a fine for a crime. We found an example of an extortionist pretending to be the French authorities.

The next part of the threat, if the extortionist has managed to bluff themselves as legitimate, is to threaten to destroy the reputation of the reader, about who will see it: friends, family, colleagues, everyone in the contact list. Even often a threat to make the videos public.

The use of shame is quite clever, because shame is exactly what stops someone from asking a friend or the IT team whether the email is genuine. They are usually left on their own to deal with this.

Almost every email comes with a deadline, and there's remarkably little variety in them. Of the emails we collected that set a deadline at all, 98% gave around 48 hours.

The deadline doesn't need to be enforced, because there's nothing to enforce. It exists to rush the recipient to act whilst they are still in an emotional state, rather than thinking about it rationally.

Another way to add emotional distress to the viewer is by leveraging the ability to add colours using HTML in emails. The use of the color red is common to create a striking appearance.

We have also seen attachments that claim to have logs of the user's "infected" machine. In a very curious example, we found that the threat actor lets the recipient know that they have attached the compromising data as further proof of being compromised, but that it is encrypted and they can decrypt it at any point.

The attached zip file contains two files. A fake "security dump", pretending to be logs from the supposed malware that is on their machine. Lots of jargon is used, including CVE numbers. The target is informed that their microphone is being listened to, they are being watched on camera, their screen is being recorded, and their keystrokes captured. A very strong bluff to throw at the recipient.

The second file is supposedly the compromising material that is encrypted. Since the user is not given a password, as it is indeed a bluff, one cannot view the exact contents of the file, but we can view the metadata of the fake collected material.

The threat actor fakes videos, screenshots, identities, logs, passwords, bank accounts, social media, and phone contacts. This has been quite a unique sample from our collected corpus.

## Analysis of Obfuscation

These emails are mass-mailed in the millions, which means they get seen by very many email security products. Despite this volume from which to tune detections upon, they still appear to land in inboxes. This section is about how sextortion emails are still passing email security.

Most of what catches spam or malicious emails are still, at some level, signature based. YARA rules, vendor content signatures, keyword lists, regex. All trying to search for known strings or crypto addresses. So conversely, the goal for the extortionist becomes creating an email that will slip past these detections. Below we will observe some of the techniques and the challenges they pose to cybersecurity defences.

One of the more simple methods is just simply breaking up any sort of possible keywords. Words that vendors will typically look for will be in the hacking terms, extortion demands, and crypto wallet formats. So these words are quite often the ones targeted for breaking up, even in the most simple format. One example breaks up the word "Hacker" with spaces, a small change that could be enough to throw off a signature, like Yara, looking for the word without spaces in it.

This sort of obfuscation will keep the text legible for the reader whilst avoiding the signatures. But for slightly more developed signatures, this requires some other methods of breaking up words. One more creative method is to split up the cryptocurrency extortion address into two parts in which the user needs foolproof instructions to copy and paste them together (also note the spelling of `B1T_C0IN`).

HTML support in email is heavily abused to add obfuscation. Take the following example.

This may look fairly legible to the human reader. But it looks very different to a piece of code or signature when viewing the source of the email. In fact this email is laden with HTML tags full of junk data, hidden from the reader with inline styles. Here the junk sits in tags with the font size set to zero; other samples in our collection hide it with `display: none`, or use both. This large amount of junk data stuffing serves to break up signature detection very effectively.

Some emails that we noted combined this technique with also using [HTML character entities](https://www.w3schools.com/html/html_entities.asp). This method involves not just the breaking up of characters, but also the substitution of popular characters for homoglyphs. Meaning that even when the HTML tag obfuscation has been removed through static deobfuscation methods, the homoglyphs add another layer of obfuscation that provides readable text that avoids signature based detections. Take the following example.

The text is still quite legible, but has a certain uncanny look to it, and one notes that the accents on the letters become immediately clear. This is due to the inserted HTML character entities encoding in the email source. Take the second word in the body "prefer". Each letter "e" has actually been replaced with the entity named "latin small letter e circumflex and hook above". Used in Vietnamese script. This is represented by the code `&#7875;`.

<table style="display:table;width:100%;overflow:hidden">
<thead><tr><th>Original</th><th>Homoglyph</th><th style="white-space:nowrap">HTML entity</th><th>Unicode character</th></tr></thead>
<tbody><tr>
<td style="font-size:1.75rem;line-height:1.2">e</td>
<td style="font-size:1.75rem;line-height:1.2">ể</td>
<td><code>&amp;#7875;</code></td>
<td>U+1EC3, Latin small letter e with circumflex and hook above</td>
</tr></tbody>
</table>

When viewing the source email, one can see how this can affect signature based detection.

This is a very effective strategy as there are a large number of homoglyphs that can be chosen or any ascii letter that appears in an email. It can also add to the ominous aesthetic of the extortion attempt.

Another method of obfuscation relies on sneaking the ransom into a different location other than the body. Primarily the attachments. This can take a simple form such as a text file:

Formats that are slightly more difficult to analyse such as word documents are commonly used as attachments. Below is an example of a PDF being used to deliver the threat.

Images provide a really fascinating method of delivering sextortion attempts. Often images with the demand message are attached in an image to the email and embedded into the body of an email. With an image, it allows the extortionist to place the message where it cannot be analysed by signatures, but can be read by the recipient. It is a fairly effective way of bypassing email defences; requiring the use of optical character recognition (OCR) to process the image to programmatically determine the threat. We have observed the use of PNG, JPG, and GIF files. The following example shows a sextortion email that is not written in the body but in fact an embedded image.

When viewing the HTML, one sees that only the image is referenced and there is no analysable body, thus being a really strong method of bypassing defences.

Another method of bypassing reputation checks is to hijack legitimate services for sending emails. We have seen a number of companies with products that have free community editions being abused to send sextortion emails. Four examples abuse the invite feature of the platforms, hijacking the trusted reputation of the platforms. These platforms are signed up to using disposable email domains or privacy email forwarders.

## Analysis of Payments

When it comes to analysing a large number of sextortion emails, it occurs to one to ask the question. "*How much money are the extortionists making?*". This is a hard question to answer as one only has access to a small fraction of a percentage of visibility into the breadth of these scams. These scams come through emails, binaries, pictures, phone apps, text messages, and more. We really are looking at the tip of the iceberg.

Currently, Intezer is tracking around \$1.4 million USD in successfully paid sextortion scams. The majority of these are sourced from email based scams. More than 99% of the paid ransoms have been observed in Bitcoin. The next largest tracked amount is Ethereum.

This amount was calculated by extracting the extortion address from the sextortion emails, as well as the demand amount, and checking these against the blockchain ledger records to determine if the extortion demand was actually paid. Here we have one example from 2024 where a sextortion email asks for a demand of \$1290 USD.

When the address is observed on the [blockchain](https://mempool.space/address/1c5V4U862UYzScN1a1RVS3DdQhbnK5dUR), it can be seen that there are multiple deposits that roughly match the ransom amount. The amount deposited by the victim is never exactly the demand amount, due to manual conversions of USD \-\> BTC.

One thing that is also noticeable about the deposits into the extortion address is that it can be determined whether it came from a direct deposit from a personal wallet or if it came from a cryptocurrency exchange. In the above example, all three came inside batch transactions. That’s a signature of exchange hot-wallet withdrawals. These victims bought bitcoin on an exchange and withdrew straight to the extortion address, which is exactly what the email tells them to do: “Just google crypto exchange”. You can see the instructions in the extortion message being followed on-chain.

The addresses are often short lived in campaigns, with a couple of outliers. Over the collected transaction data that we have sourced, the median victim payment window is 5.1 days, with the median time between payments of 0.9 days (if more than one payment recorded on an extortion address). This shows that payments arrive in a quick burst as opposed to a long trickle over a campaign's life. Emails go out, the people who are going to pay, will pay almost immediately. It fits the mostly two-day deadline doing its job. The median time it takes for a threat actor to cash out an extortion address is 29.9 days. So the rough operating manual for these sextortion emails are: collect for a week, wait a month, move it.

When it comes to the criminals looking to cash out. They need a method in which to launder the cryptocurrency. With the main cryptocurrencies having a public ledger. Payments can be quite effectively tracked, and thus there is a chance for the extortionist to get caught by authorities when trying to use the ill gotten gains. There are a few methods in which the extortionists launder out the crypto. The first move is usually to sweep several extortion addresses into one. It is not laundering in itself, but it is what turns a scatter of small payments into a single balance worth moving.

The collected crypto is often moved into a cryptocurrency mixer (also known as a tumbler or blender). This is a method of laundering crypto through pooling the assets with other users' assets, obfuscating who owns what. The funds are then output (minus a fee), into one or more new wallet addresses. This process can be repeated hundreds of times to fully obscure and successfully launder the funds.

Another method of laundering is through no-KYC (Know your Customer) crypto swap services. These are effectively cryptocurrency exchanges that are completely anonymous, and thus serve the purposes of laundering quite effectively. A cybercriminal using an anonymous crypto swap exchange to convert extorted bitcoin to a privacy coin will serve the purpose of breaking the on-chain link just as effectively as a mixer and without the need to trust a pool.

In summary, we have tracked around \$1.4 million USD in extorted cryptocurrency. We have observed the following languages being used. This is clearly a non exhaustive list but it proves that sextortion is a global scam issue.

And we have observed the following currencies being asked for in the extortion demands. Note that Bitcoin, Ethereum, and Solana were the only currencies that we observed being asked for directly, rather than being asked to pay a fiat currency amount converted into the demanded cryptocurrency.

We analysed the spread of demands for when we found an extortion that was successful. This was the following spread of demands:

{{< figure src="images/fig37.webp" alt="Bar chart of paid sextortion demands, peaking at 750 to 999 dollars (31%) and 1250 to 1499 dollars (35%)" caption="Figure 37: The spread of sextortion demands that were paid" loading="lazy" >}}

The majority of paid demands, that were successful, rested roughly between \$1000 to \$2000 USD. That appears to be the sweet spot of what many of these sextortion campaigns can get away with demanding. Any lower, and it is probably not worth the effort to the extortionist, and might risk the recipient questioning as to why their reputation is valued so lowly. Any higher and this appears to be too much of a financial burden, or these higher values are reserved for more targeted extortions where the threat actor has more of a leverage. We have observed some very large demands, including \$1,000,000 USD, but we have not observed this being paid.

When it comes to delivery of these types of sextortion emails, around 80% of the deliveries came from spoofed emails. Quite often these spoofed messages come from botnets. In fact we found in our collections the Phorpiex Botnet sending a lot of these. A full analysis of one of these Phorpiex samples can be seen in the [Appendix](#phorpiex-botnet).

In a curious example, we have seen ransomware combined with dropping a sextortion email. This seems quite uncommon when looking into our corpus and may be an anomaly.

As well as encrypting files, it also runs the following commands:

```bat
:: Delete all Volume Shadow Copies silently (removes restore points)
vssadmin delete shadows /all /quiet

:: Delete shadow copies again, through WMI as a backup method
wmic shadowcopy delete

:: Stop Windows from showing boot-failure / recovery prompts
bcdedit /set {default} bootstatuspolicy ignoreallfailures

:: Disable Windows Recovery Environment (no automatic repair)
bcdedit /set {default} recoveryenabled no

:: Delete the Windows Backup catalog so existing backups can't be restored
wbadmin delete catalog -quiet

:: Parent cmd.exe wrappers that launched the above
cmd.exe /C vssadmin delete shadows /all /quiet & wmic shadowcopy delete
cmd.exe /C bcdedit /set {default} bootstatuspolicy ignoreallfailures & bcdedit /set {default} recoveryenabled no
cmd.exe /C wbadmin delete catalog -quiet
```

It is quite a unique combination of threats.

## Where Does It Go From Here?

So how big is the sextortion market? It is very hard to tell because of the nature of the crime and the lack of visibility into global emails and messages. Given the numbers that we have found successfully extorted, already reaching the millions of dollars. It is not entirely unreasonable to assume that this market goes into the tens of millions to hundreds of millions of dollars.

It is an uncomfortable subject, and that is a large part of why it works. Nobody wants to be the person who forwards one of these to the IT team. The shame the attacker is counting on is the same shame that stops people reporting it, which means the scale of the problem is almost certainly larger than anything we can measure.

It is also not a niche issue. We see these in security operations constantly. What makes it different from most of what we deal with is that the target is a person rather than a system. There is no patch for this. The damage lands on someone's evening, their sleep, their marriage. In a work context that shows up as stress, lost productivity, sick leave, and in the worst cases people quietly moving company money to make the problem go away.

Most of the emails that we looked at are obviously just a bluff. There is no video, there is no malware, and the password they quoted came from a breach dump that has been circulating for years. If there is one thing worth taking from any of this, it is that.

The part that is concerning is that it will stop holding true. AI breaks that trade-off. Gathering real details about an individual used to cost time, which is why these emails lean on little personal detail and a lot of vague threats. That cost is collapsing. The same message with a real employer, a real colleague's name and a real street address is a different thing entirely. AI can very easily scrape open source information and social media to get a solid profile of the potential recipient. It will learn who your friends are; who your family are; where your abode is; and more.

It goes further than better writing. AI can hold a conversation, and using it to befriend someone and talk them into sending compromising material is already happening rather than theoretical. At that point there is no bluff left, because the material is real and the victim handed it over. This is extremely common on dating apps now.

Then there are deepfakes. We are already seeing extortion that comes with an image of the victim attached, generated rather than captured. For most people that is a very low bar and can still cause them to pay.

So the advice stays the same, and it is still the right advice. Do not pay, do not reply, change the password they quoted. But the comfortable part of that advice, the bit where you can tell someone with confidence that no video exists, is the part that will not hold forever.

## Phorpiex Botnet {#phorpiex-botnet}

Phorpiex is a worm that has been around for a long time. In February 2016, [Johannes Bader](https://bin.re/blog/phorpiex/) wrote a detailed analysis of the malware on his blog. The malware used IRC for command and control. One of its functions was to send spam or phishing emails. Later in October 2019, [Check Point Research](https://research.checkpoint.com/2019/in-the-footsteps-of-a-sextortion-campaign/) released a report on a sextortion campaign. In this report, Check Point identified Phorpiex as the originator of the sextortion emails. By this time, the emailing functionality had been separated out into a standalone executable that was spreading as an attachment in the sextortion emails. Seven years later, in 2026, the malware is still actively sending sextortion emails. This report documents the changes to the malware and what has stayed the same during its 10+ years of activity.

The variant still active in 2026 is very similar to the version Check Point Research documented in their [report](https://research.checkpoint.com/2019/in-the-footsteps-of-a-sextortion-campaign/). The IRC component is long gone, but the two versions still share some functionality. The 2026 variant still uses a similar mutex value and removes the Zone information (to remove the "Mark of the Web") from itself. The firewall exclusion, however, is gone. To check network connectivity, the bot just tests whether it can contact Yahoo's mail server, which it resolves through an MX record lookup.

The malware needs to fetch files hosted on a web server. These files hold a copy of a binary, usually itself or a new version, and a list of email credentials. In the current versions, the URL to this web server is obfuscated. The pseudo-code in the code snippet below shows how the URL is "decrypted". It has a 4-byte key that is XORed against each byte in the URL string before a bitwise NOT operation is applied. The process is a convoluted way of XORing each byte with a single value. This is because `~(0x54^0x6d^0x6c^0x72) = 0xd8`, so the URL string can be decrypted by XORing it with `0xd8`.

```c
key = (char *)L'\x726c6d54';
buf_cur = 0;
while( true ) {
  len = strlen(buf);
  if (len <= buf_cur) break;
  key_cur = 0;
  while( true ) {
    len = strlen((char *)&key);
    if (len <= key_cur) break;
    buf[buf_cur] = buf[buf_cur] ^ *(&key + key_cur);
    key_cur = key_cur + 1;
  }
  buf[buf_cur] = ~buf[buf_cur];
  buf_cur = buf_cur + 1;
}
return buf;
```

All downloaded files are stored in the `%TEMP%` folder, disguised as JPG files. The binary it sends as an attachment is placed in a ZIP file. The archive is built on the fly. The code snippet below shows the population of the ZIP header. This logic has stayed consistent for the past 10 years.

```c
memset(&zip_header,0,30);
memset(&buf_46,0,46);
memset(&buf_22,0,22);
local_438 = 0;
zip_header.magic_number = 0x04034b50;
zip_header.version = 10;
local_462 = 10;
zip_header.flag = 0;
local_460 = 0;
zip_header.method = None;
local_45e = 0;
mw_set_time_based_on_now((ushort *)&zip_header.last_mod_time,(ushort *)&zip_header.last_mod_date);
mod_time = zip_header.last_mod_time;
mod_date = zip_header.last_mod_date;
crc_checksum = mw_calc_checksum(hFile_a);
zip_header.crc32 = crc_checksum;
compressed_file_size = GetFileSize(hFile_a,(LPDWORD)0x0);
zip_header.compressed_size = compressed_file_size;
uncompressed_file_size = GetFileSize(hFile_a,(LPDWORD)0x0);
zip_header.uncompressed_size = uncompressed_file_size;
err = lstrlenA(scr_file);
zip_header.extra_field_length = 0;
local_44a = 0;
local_43e = local_438;
file_length_field_value = (short)err;
zip_header.file_name_length = (short)err;
// Write ZIP header to file.
WriteFile(hFile_zip,&zip_header,30,&local_8,(LPOVERLAPPED)0x0);
```

The malware's purpose is to send a massive number of emails. It does so by creating multiple threads. In Check Point's report from 2019, the malware used 15k threads. In 2026, the malware uses the same thread-creation code, but the loop counts have been reduced so that it creates only 5k threads.

```c
for (i = 0; i < 100; i = i + 1) {
  for (j = 0; j < 50; j = j + 1) {
    CreateThread((LPSECURITY_ATTRIBUTES)0x0,0,email_worker,(LPVOID)0x0,0,
                 (LPDWORD)0x0);
    idx = rand();
    Sleep(idx % 0x32 + 0x32);
  }
  Sleep(20000);
}
```

The worker thread selects a random entry from the email credential list. It uses the reservoir sampling algorithm to randomly make the selection. This logic has not changed since the IRC bot. A pseudo-code representation of the code is shown in the snippet below:

```c
_Seed = GetTickCount();
srand(_Seed);
_File = _wfopen((wchar_t *)&num_txt_file_path,L"r");
if (_File != (FILE *)0x0) {
  idx = 0;
// Use reservoir sampling to select a random line.
  while (tmp = fgets(read_buffer,260,_File), tmp != (char *)0x0) {
    idx = idx + 1;
    rand_num = rand();
    if ((double)rand_num / 32767.0 <= 1.0 / (double)idx) {
      strcpy(selected_line,read_buffer);
    }
  }
  fclose(_File);
}
```

The line it expects is a credential line of the form `email_address:password`. This is the same format the version in Check Point's report expects, but it differs from the IRC bot's mailing thread, which expected the format `<server>|<username>|<password>|<port>`. The code snippet below shows how the line format is checked.

```c
tokens = mw_substr(selected_line,"@");
if ((((tokens != (char *)0x0) && (tokens = mw_substr(selected_line,"."), tokens != (char *)0x0))
    && (tokens = mw_substr(selected_line,":"), tokens != (char *)0x0)) &&
   (tokens = strtok(selected_line,":"), tokens != (char *)0x0)) {
  mw_send_email(tokens);
}
```

Although the malware verifies that the line follows a format that includes a password, neither the 2019 nor the 2026 version of Phorpiex uses the password. The AUTH step from the IRC version has been removed. Another thing that has been removed in the latest version is the DNS lookup of the fake sender domain. Instead, the malware connects to the MX server and delivers the email as if it were sent by the recipient. The code snippet below shows the building of the email data that is sent to the mail server.

```c
case SEND_MAIL_FROM:
  wsprintfA(mail_from_buf,"<%s>",email_address);
  mail_from_len = wsprintfA(buf,"MAIL FROM: %s\r\n",mail_from_buf);
  success = mw_send_msg(socket,buf,mail_from_len);
  if (CONCAT31(extraout_var_00,success) == 0) {
    state = FAILURE;
  }
  else {
    state = SEND_RCPT_TO;
  }
  break;
case SEND_RCPT_TO:
  rcpt_len = wsprintfA(buf,"RCPT TO: <%s>\r\n",email_address);
  success = mw_send_msg(socket,buf,rcpt_len);
  if (CONCAT31(extraout_var_01,success) == 0) {
    state = FAILURE;
  }
  else {
    state = SEND_DATA_REQUEST;
  }
  break;
```

The email data has stayed mostly the same, going all the way back to 2016. For example, the snippet below shows the fake "Received" headers the malware uses.

```text
Received: from %s ([%d.%d.%d.%d]) by %s with MailEnable ESMTP; %s\r\n
Received: (qmail %s invoked by uid %s); %s\r\n
```

The same format strings can be found in the IRC sample (SHA-256 `b45c7ac7e1b7bbc32944c01be58d496b5e765a90bd4b1026855dd44cea28cd12`) that Bader analyzed and wrote about in 2016:

```nasm
add          esp, 0x04
push         eax
push         "Received: from %s ([%d.%d.%d.%d]..y %s with MailEnable ESMTP; %s\r\n"
lea          edx, [ebp-0x828]
push         edx
call         jmp_msvcrt.sprintf
; -----
add          esp, 0x04
push         eax
push         "Received: (qmail %s invoked by uid %s); %s\r\n"
lea          edx, [ebp-0x828]
push         edx
call         jmp_msvcrt.sprintf
```

> Note: the disassembler truncates the first string in the listing above (shown as `..y`). The full string in the sample matches the one used by the 2026 version.

One thing that has changed in the email data is that the subject is no longer randomly selected from a list. Instead, the malware uses a single subject for all emails.

The code logic that performs the communication with the mail server has been rewritten in the current version. Instead of branch conditions, it is now implemented as a state machine. The function uses a loop with only one read call and sends different responses based on the current state. The older versions used nested conditions with multiple read calls.

## IOCs

<div style="overflow-x:auto;margin-block:1.5rem">
<table style="display:table;width:100%;overflow:hidden">
<thead><tr><th>SHA-256</th><th>Description</th></tr></thead>
<tbody>
<tr><td><code style="white-space:nowrap;word-break:normal">1560602f3233ec1132f651ad6686277526a00317749e68510eb538a0fa85af7b</code></td><td>Phorpiex</td></tr>
<tr><td><code style="white-space:nowrap;word-break:normal">1b945b9cc9a72d159b890cf38810d30848e418979e484fb3d30da63a9838f3c5</code></td><td>Sextortion ransomware</td></tr>
</tbody>
</table>
</div>
