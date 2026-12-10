# Arafat Hossain Literary Portfolio
Static GitHub Pages site. Original writing paragraphs are preserved in content/*.json; writings.json is the metadata index.

Add a poem: create content/new-id.json as {"paragraphs":["exact text"]}, add one item in writings.json, then run node scripts/generate-pages.js to create its URL page.

Novel chapters: edit content/achena-keu-chapters.json and the novelChapters metadata in writings.json. Set comingSoon:true for locked chapters; existing chapters currently remain free.

Replace placeholders: Formspree REPLACE_FORM_ID; newsletter REPLACE_NEWSLETTER_ENDPOINT; Giscus values in assets/js/giscus-config.js; social links in assets/js/app.js. Email is already set to the public email from the existing site.
