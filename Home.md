Welcome to the ABCnews-web-scrapper wiki!

ABCnews-web-scrapper is a code that inputs an url of a ABC news article and it should output the following

- article_title
- author name
- article_content (structured in paragraphs)

Below is how I approached this
-> Create an object ABCnews
-> Input an url from the user
-> get_html(url)
-> store Article title, article date, article content in a structured format 
-> Display Article title, article date, article content