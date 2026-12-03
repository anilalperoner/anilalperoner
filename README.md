<p align="center"><img src="banner.svg" alt="Anıl Öner: firmware for small synths" width="900"></p>

```console
$ whoami
anil
$ cat /etc/passwd | grep anil
anil:x:1337:37:Anıl Öner:/home/anil:/bin/synth
$ echo $INTERESTS
bWFrZXIgLyBjcmVhdGl2ZSAvIGRqICsgdmo=
$ ls ~/firmware ~/tools ~/docs
/home/anil/firmware:
yanki-smk37-pro/   choppah-smk37-pro/   hello-smk37/

/home/anil/tools:
smk37-first-backup/   smk37-switch/   smk37-dsp-lab/   smk37-midi-map/   fl-studio-smk37/

/home/anil/docs:
smk37-porting-guide/   awesome-smk37/   smk37-faq/
```

## ~/firmware

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/anilalperoner/yanki-smk37-pro"><img src="https://raw.githubusercontent.com/anilalperoner/yanki-smk37-pro/main/docs/img/bank-a.png" width="100%" alt="YANKI on the SMK-37"></a>
<h3><a href="https://github.com/anilalperoner/yanki-smk37-pro">YANKI</a></h3>
An original mono synth for the M-VAVE SMK-37 Pro: a dirty space delay that runs away, 16 machine effects
(ground hum, brownouts, packet loss, a vocoder ghost, a mimic), locked to a BPM, a MIDI clock and a key.
A Nokia LCD in a server rack.<br><br>
▶ <a href="https://github.com/anilalperoner/yanki-smk37-pro/blob/main/docs/audio/space-delay.mp3">space delay</a> ·
<a href="https://github.com/anilalperoner/yanki-smk37-pro/blob/main/docs/audio/all-effects.mp3">the machine</a> ·
<a href="https://github.com/anilalperoner/yanki-smk37-pro/blob/main/docs/audio/vocoder-ghost.mp3">the ghost</a>
</td>
<td width="50%" valign="top">
<a href="https://github.com/anilalperoner/hello-smk37"><img src="https://raw.githubusercontent.com/anilalperoner/hello-smk37/main/docs/img/screen.png" width="100%" alt="hello-smk37: every control on the screen"></a>
<h3><a href="https://github.com/anilalperoner/hello-smk37">hello-smk37</a></h3>
The smallest firmware that reads every control of the SMK-37 Pro and shows it live: 37 keys and 16 pads with
velocity, K1 as MASTER in dB, faders with soft takeover, wheels, 18 buttons. A template: copy it, make it yours.
<br><br>
<code>template</code> · <code>v0.1 beta</code> · built on <a href="https://github.com/charlesvestal/fm1-base">fm1-base</a>
<h3><a href="https://github.com/anilalperoner/choppah-smk37-pro">CHOPPAH SMK-37 Pro</a></h3>
The Amen-break chopper, ported to the M-VAVE SMK-37 Pro keyboard.
<br><br>
<code>beta</code> · open source · built on <a href="https://github.com/charlesvestal/fm1-base">fm1-base</a>
</td>
</tr>
</table>

## ~/tools

| | |
|---|---|
| [**smk37-first-backup**](https://github.com/anilalperoner/smk37-first-backup) | the first full flash backup, before anything is flashed: one command, nothing written, a checker for every copy |
| [**smk37-switch**](https://github.com/anilalperoner/smk37-switch) | move a keyboard between firmwares one safe step at a time: SHA-256 checked, through V016 between two custom ones |
| [**smk37-dsp-lab**](https://github.com/anilalperoner/smk37-dsp-lab) | hear a sound before the keyboard does: YANKI's engine played from a text score to WAV |
| [**smk37-midi-map**](https://github.com/anilalperoner/smk37-midi-map) | what every control sends on the stock firmware, measured, not guessed <code>measuring</code> |
| [**fl-studio-smk37**](https://github.com/anilalperoner/fl-studio-smk37) | the SMK-37 as an FL Studio controller: faders to the mixer, knobs to the channel <code>measuring</code> |

## ~/docs

| | |
|---|---|
| [**smk37-porting-guide**](https://github.com/anilalperoner/smk37-porting-guide) | bringing an fm1-base firmware to the SMK-37, step by step: the board layer, the flash rules, the tests (EN / TR) |
| [**awesome-smk37**](https://github.com/anilalperoner/awesome-smk37) | every SMK-37 firmware, tool and document, grouped by what it does |
| [**smk37-faq**](https://github.com/anilalperoner/smk37-faq) | questions, answers and fixes for the stock keyboard: USB, Bluetooth, DAWs, the synth, updates; every answer with its source (EN / TR) |

```console
$ gh search prs --author anilalperoner
genkigenki/fm1-to-smk37  #36  docs/03: where fm1-base apps find an SMK-37 layer
```

## ~/www

<p align="center"><a href="https://aniloner.com/?cmd=firmware"><img src="terminal.svg" alt="the terminal at aniloner.com: click to boot" width="900"></a></p>

<sub>// more at <a href="https://aniloner.com">aniloner.com</a>. transmission ends. the echo keeps going.</sub>
