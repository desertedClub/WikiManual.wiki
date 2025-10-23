# Table of contents
1. [Titles and subtitles](#Titles-and-subtitles)
>1.1. [Titles](#Titles)<br>
>1.2. [Subtitles](#Subtitles)
2. [Tables](#Tables)
>2.1. [Steps to create a table](#Steps-to-create-a-table)<br>
>2.2. [Final table](#Final-table)
3. [Upload images and files](#Upload-images-and-files)
>3.1. [Upload images](#Upload-images)<br>
>3.2. [Upload files](#Upload-files)
4. [References](#References)
>4.1. [Website references](#Website-references)<br>
>4.2. [Video references](#Video-references)
5. [Formatting text](#Formatting-text)
>5.1. [Bold text](#Bold-text)<br>
>5.2. [Italic text](#Italic-text)<br>
>5.3. [Underlined text](#Underlined-text)<br>
>5.4. [Sub- and superscript text](#Sub--and-superscript-text)<br>
>5.5. [Using mixed formatting](#Using-mixed-formatting)

# Titles and subtitles
This section will help with adding titles and subtitles.
## Titles
To add a title use "#" in front of the text.

## Subtitles
To add a subtitle use "##" in front of the text.

# Tables
## Steps to create a table
Here are the steps to create a table:
1. Mark the columns using '|'. Like this: "| col1 | col2 |".<br>
2. Add a new row, considering how many columns there are. Like this: "|---|---|".<br>
3. Add as many rows like the first one as needed.

## Final table
This is the final table with first number being the number of the row, second number - number of column.
|11|12|13|...|
|---|---|---|---|
|21|22|23|...|
|31|32|33|...|

# Upload images and files
## Upload images
Here are the steps to add an image using its URL:
1. Add '!' at the start of the line.
2. Write the keyword 'image' inside square brackets ('[ ]').
3. Paste the URL of the image in normal brackets. Example: ( url )

Here is an uploaded image of a beautiful Borzoi dog:<br>
![image](https://tse1.mm.bing.net/th/id/OIP.UoMllkWgccVptgB3yDnN_gHaE7?cb=12&rs=1&pid=ImgDetMain&o=7&rm=3)

## Upload files
Here are the steps to upload a file:
1. Upload a file to the current GitHub repository.
2. Write the display name of the file in square brackets. Example: [ textfile.txt ]
3. Add the link to the file in normal brackets right after. Example: ( url )

Here is an uploaded text file:
[textfile.txt](https://github.com/desertedClub/WikiManual/blob/main/textfile.txt)<br>
This can also be used to upload images that are already files in the repo.

# References
## Website references
Here are the steps to add a website as a reference:
1. Write the display name of the website in square brackets. Example: [ YouTube ]
2. Add the link to the website in normal brackets right after. Example: ( url )

Here is a reference to YouTube:
[YouTube](https://www.youtube.com/)
## Video references
Here are the steps to add a video reference:
1. Add opening and closing 'div' tags.
2. Inside the container, add an 'a' tag with the attribute 'href=', followed by the URL of the video.
3. Add an 'img' tag with the attribute 'src=', followed by the URL of the thumbnail of the video.

Added video:
<div align="left">
  <a href="https://youtu.be/kYVgDD0U9ks?si=lNNTLVl1x2-ddY9F">
    <img src="https://i.ytimg.com/vi/kYVgDD0U9ks/hq720.jpg?sqp=-…BACGAY4AUAB&rs=AOn4CLALERYF0u_nIicsMb1nX4b3MPDUEA" style="width: 20px;">
  </a>
</div>

# Formatting text
## Bold text
To make text **bold**, use '**' before and after text.
## Italic text
To make text _italic_, use '_' before and after the text.
## Underlined text
To <ins>underline text</ins>, use opening and closing 'ins' html tags.
## Sub- and superscript text
To <sub>subscript</sub> and <sup>superscript</sup> text, use opening and closing 'sub' or sup' html tags, respectively.
## Using mixed formatting
To make text _**italic+bold**_, use bold[5.1.] and italic[5.2.] tags.<br>
To make text <ins>**bold+underlined**</ins>, respective bold tags[5.1.] opening and closing tags[5.3.] before and after the text.<br>
To make text <ins>_italic+underlined_</ins>, use italic[5.2.] and respective opening and closing tags[5.3.] before and after the text.<br>
To make text that is <ins>_**bold+italic+underlined**_</ins>, use italic[5.2.] and bold[5.1.] tags before after the text, with opening and closing tags[5.3.] respectively.