Quokka is a social media application that lets users create memories and foster relationships. It allows users to create and share posts with rich text, location data, and images. 

[Live Link](https://quokka-yq9w.onrender.com/)
[ORIGINAL WIREFRAMES](https://www.figma.com/file/ybB5SxBFIVSSNR7wg5lafF/Wireframes?node-id=0%3A1&t=OjEqmlRYclixKcIY-1)

## WYSIWYG Rich Text Editor

<img width="812" alt="image" src="https://user-images.githubusercontent.com/14003649/213982147-b59b6ff1-78d0-41f4-9992-ddecfae293e6.png">

Allowing users to fully express themselves through their writing requires formatted text, so we implemented Quill -- a WYSIWYG rich text editor. Under the hood, it uses html to allow users to bold and italicize text, create list items, and create headers.  We had to parse the HTML data securely and consider how to handle the broader implications of user-styled content when writing our own CSS. 

`
parent descendant {
  property: value;
}
`

## Location Data

<img width="1011" alt="image" src="https://user-images.githubusercontent.com/14003649/213982340-b89cdda0-f2f9-4bdd-8f9e-4bed7623e732.png">


