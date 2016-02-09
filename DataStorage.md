# Metadata Extraction
We will be using MongoDB as our storage engine when extracting metadata from the documents gathered from the crawler. The following fields will likely be the data we store (but are subject to change)

```javascript
/**
 * @property {String} url- the url of the crawled document 
 * @property {String} fileName - hashed url + file extension (maybe MD5 hash?)
 * @example
    {
        url: "https://google.com",
        fileName: "99999ebcfdb78df077ad2727fd00969f.html"
    }
 */
```