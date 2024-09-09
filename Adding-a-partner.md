## How to add a new partner:

1. Add partner logo under [partners](../tree/main/images/partners) folder. The logo should be an image (`png` or `jpg`). 
2. Add a partner story as a `pdf` file under [stories](../tree/main/stories/).
3. Download the [partners.csv](../tree/main/data) file.
4. Add a new row per story to the [partners.csv](../tree/main/data).
5. Upload the updated partners.csv file under the the same directory([data folder](../tree/main/data)).

**Note: Please make sure that the partner logo and story name are spelled exactly the same way in [partners.csv](../tree/main/data). This includes letter casing, and any special symbols**

## About the structure

Partners data is stored in [partners.csv](../tree/main/data). To add a new partner download partners.csv and add a new row to this file. You can download the file, edit, export as csv, and upload it in the same folder with the same name (partners.csv). The following information is available for each partner:

* `partner_name` - Name of the partner
* `partner_type` - `managing` (reserved for BNEF and KADIN), `contributing` (if they provide a story), or `supporting`.
* `partner_category` - Category that will be used to filter the stories on the `/stories` page
* `partner_logo` - Logo of partner company
* `story_title` - Name of the story provided by this partner
* `story_description` - Short description to be displayed under the story name
* `story_url`- Link to the story as a pdf file.
* `date`- Date when the story was published.

Each partner must include at least the `partner_name` and `partner_type`.

## Storing partner logos
Logos should be stored under the [partners](../tree/main/images/partners) folder.

## Storing stories as pdfs
Stories as pdf files should be stored under [stories](../tree/main/stories).

## Multiple stories per partner

In the case when a partner provides more than 1 story, please add a new row for each story and repeat the `partner_name`, `partner_type`, `partner_category`, and `partner_logo`.