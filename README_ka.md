# ქართული ენის AI მოდელირების მონაცემთა სისტემა v1.1

ეს repository წარმოადგენს ქართული ენის AI მოდელირებისთვის, benchmark-ის განვითარებისთვის და ქართული ენის ციფრული სუვერენიტეტისთვის მომზადებულ ღია, სტრუქტურირებულ და მრავალფენიან AI-readable მონაცემთა სისტემას.

v1.1 release მოიცავს დაახლოებით **12 მილიონი LLM-token-ის** მოცულობის ქართულ ენობრივ რესურსს, რომელიც მომზადებულია derived linguistic units-ის ფორმატში. ის არ შეიცავს სრულ წიგნებს, სრულ სტატიებს, თავებს, გვერდებს ან გრძელ მონაკვეთებს. ის შედგება მოკლე ენობრივი ერთეულებისა და მოკლე ტექსტური ამონარიდებისგან.

მომზადებულია **ბიზნესისა და ტექნოლოგიების უნივერსიტეტის (BTU)** მიერ, თბილისი, საქართველო.

English version: [README.md](README.md)

## ჩამოტვირთვა

სრული ZIP ფაილი ხელმისაწვდომია GitHub Release-ში:

[ჩამოტვირთეთ უახლესი release](../../releases/latest)

პირდაპირი ZIP ჩამოტვირთვა:

```text
https://github.com/BTU-Business-and-Technology-University/georgian-language-ai-modeling-dataset/releases/latest/download/georgian_language_ai_modeling_dataset_v1_1.zip
```

## შიგთავსი

მონაცემები დაყოფილია თორმეტ საჯარო ფენად: wordforms, verbs, sentences, case matrix, idiom და value units, domain terms, measurement და quantity units, quote და speech units, AI error candidates, article titles, core concepts და official data units.

მონაცემები ინახება JSONL ფორმატში, სადაც თითო ხაზზე დგას ერთი დამოუკიდებელი JSON ობიექტი. ეს ფორმატი მოსახერხებელია AI და NLP pipeline-ებისთვის, benchmark ამოცანებისა და dataset indexing-ისთვის.

## სამეცნიერო სტატუსი

ეს არის clean candidate research dataset, არა gold benchmark და არა საბოლოო ეროვნული ენობრივი მოდელი. შემდეგი ეტაპია ექსპერტული ვალიდაცია და რამდენიმე AI სისტემაზე რეალური ტესტირება.

## მიზანი

Dataset-ის მიზანია, AI სისტემებს დაეხმაროს ქართული ენის გაგებაში არა მხოლოდ როგორც ზედაპირული ტექსტის, არამედ როგორც მრავალფენიანი გრამატიკული, სემანტიკური, კონტექსტური და კულტურული სისტემის.

## ლიცენზია

გავრცელებულია Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0) ლიცენზიით. არაკომერციული კვლევითი, საგანმანათლებლო და შეფასებითი გამოყენება თავისუფალია BTU-ს მითითებით. კომერციული გამოყენება საჭიროებს BTU-ს ცალკე ნებართვას. იხილეთ [LICENSE](LICENSE).
