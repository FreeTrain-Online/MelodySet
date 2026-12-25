# MelodySet

MelodySet adds Japanese railway departure melodies, chimes, and bells to FreeTrain. Each plugin defines its sounds in a `plugin.xml` manifest and ships the corresponding WAV files.

## Provenance

This package comes from the **FreeTrain EX A-version** project. The upstream MelodySet release was announced on 27 April 2010. The source archive is `MelodySet20100427.zip` from OSDN.jp (formerly SourceForge.jp), hosted on the IIJ mirror. [Original ZIP archive](https://ftp.iij.ad.jp/pub/osdn.jp/freetrain-exav/47178/MelodySet20100427.zip) · [Release announcement](https://w.atwiki.jp/freetrain-exav/pages/151.html)

## Included plugins and credits

| Plugin | Author | Sounds |
| --- | --- | --- |
| [♪発メロセット♪](plugins/Hatsumelo/plugin.xml) (`Hatsumelo`) | いっちー (Itchy) | Departure melodies and chimes from Japanese railway stations and trains |
| [国鉄発車ベル](plugins/info.hiyohiyo.riorio.freetrain.hatsubell/plugin.xml) | りおりお (Riorio) | Two Japanese National Railways departure bells |

The melodies and chimes are recordings captured in Japan by community members, collected and compiled by Itchy and Riorio.
The FreeTrain Online project does not claim any copyright of these recording.

## Changes from the original MelodySet release

- The `1703d.Hatsumelo_rev.2.general_rc` plugin was removed to avoid content restrictions.
- The `plugin.xml` manifests now use UTF-8 and English source text, with Japanese translations in `<localizations>` blocks.
