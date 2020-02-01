
### 1. **Why not include MS Identity?**

    It's not included out of the box because of two reasons:

       1. Not everyone uses Identity and may have rolled their own Authorization/Authentication scheme.
       2. Users may not want a user-centric dashboard; Simply display a static dashboard with no interactive widgets.

### 2. **Why didn't you use <blah.blah> JavaScript framework?**

    I'll be honest. When initially starting this project, the dashboards I previously built were created using native JavaScript. I decided to move forward with native JS for four reasons:
       1. JavaScript is the common denominator for the web so it made sense to update my library.
       However, there is one exception I'm considering: TypeScript. At one point, I may move it over to TypeScript, 
       but for now, I decided to keep it simple.
       2. Native JavaScript is small when written well. With the web becoming bloated with all of 
       these frameworks, I wanted to keep it lean. **The entire JavaScript for this project is 13.6k.**
    3. It uses most of the latest ES2015 features like fetch and arrow functions so extra 
       libraries aren't required. (sorry IE).
    4. I found a Bootstrap library written in native JavaScript. ;-)
 