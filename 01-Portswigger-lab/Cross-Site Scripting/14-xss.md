Lab: Reflected XSS with some SVG markup allowed
![xss 14](image/xss14b.png)
This vulnerability occurs because the web application reflects user input directly into the HTML without proper encoding, relying instead on an incomplete blacklist filter that blocks common tags (like <script>) while forgetting specific SVG elements. In the payload "><svg><animatetransform onbegin=alert(1)>, the "> breaks out of the current HTML context, <svg> opens an unblocked vector graphics container, and <animatetransform> introduces an animation element that the server fails to filter out. Finally, the unblocked onbegin event handler automatically triggers the moment the page renders and the animation starts, executing alert(1) without requiring any user interaction.
![xss 14 ](image/xss14p.png)
The Lab is solved
![xss 14 ](image/14xssa.png)
