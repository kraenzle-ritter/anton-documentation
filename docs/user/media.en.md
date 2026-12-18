# Media

When media are imported, Anton normally creates an access copy. This is optimised for use on the web. Unless they are blocked for other reasons, external users only have access to this web version.

## Media formats

As a general rule, it is advisable to use as few different formats as possible as input formats. This keeps handling and long-term maintenance more manageable and simpler. There are also file formats that are better suited to archiving than others. Numerous state archives and bodies specialising in digital preservation provide information on this.

For the following formats, Anton produces access copies; an extension can easily be implemented at any time if required. Importing other formats is possible but should be tested where feasible. Some formats are not converted (e.g. DOCX, XLSX, TXT, ZIP).

### Photo  
- TIFF  
- JPEG2000  
- PNG  
- JPEG

### Documents  
- PDF/A
- PDF

### Video
- MP4  
- Quicktime

### Audio
- WAV  
- MPEG  
- MP3  

## Technical metadata (AV)

Anton measures sound and video with `ffprobe` at ingest and shows the values
on the medium under «Technical characteristics»: container, duration, bit rate,
picture (codec, size, aspect ratio, frame rate) and sound (codec, channels,
sample rate, bit depth). For older media the nightly run of the format
validation adds the characteristics.

The values also go into the RDF export (Memobase, RiC and A+ profiles) as
EBUcore properties, see [RDF export](../admin/download-rdf.md). For photographs
only the picture size goes along.

## Alternative text {#alternativtext}

On the record's media page an alternative text can be entered for each image, one per language. It describes the image for people who cannot see it, for instance with a screen reader. Without one, the title of the record is used.

## Changing the order of media

The order of the media of a unit of description can be changed without
having to delete them and upload them again.

In the **media tab** of the unit of description, each medium has a pair of arrow
buttons (↑ ↓). A click moves the medium one position within its collection. On
the first and the last medium, the respective button is disabled.

The order applies to the gallery of the unit of description and to the thumbnail in the list: both start with the first medium. A newly uploaded medium goes last.

The general gallery across all units of description shows the newest first. The thumbnail in the results of Search V2 does not follow the arrow buttons yet.

Images and documents are sorted separately: an image cannot swap places with a
document.

Reordering is a visible change and is recorded accordingly on the record
(modification date, editing person, edit log). It requires the same permission as
deleting a medium.


## Providing original media
To make the original media available to customers, open the media tab in a unit of description:

![Media tab](images/transfer-ordner-1.png)
 
There, click the «Copy master to the transfer folder» button.

![Copy master to the transfer folder](images/transfer-ordner-2.png)

Copy the link by clicking «Copy link to clipboard».

![Copy master to the transfer folder](images/transfer-ordner-3.png)

Send the link to the customer by email. The link is valid for one week, after which the copied file is deleted automatically. Every copy gets a link of its own that cannot be guessed. Whoever has the link can download the file without signing in, so send it only to the person it is meant for.
