# Cannabis.ca.gov

## Design

<a href="https://www.figma.com/file/9FTGOPO5HlsLfYuNrtL9IM/cannabis.ca.gov-screens?node-id=436%3A0">Figma</a>

## Related repos

This project is being used to bootstrap the <a href="https://github.com/cagov/design-system">design system</a> so components are being designed as design system members and applied to the cannabis site.

We are using custom Gutenberg blocks to provide a friendly, accessible authoring environment with design constraints. <a href="https://github.com/cagov/ca-design-system-gutenberg-blocks">custom blocks repo</a>

Deployment is handled by a [wordpress-to-github](https://www.npmjs.com/package/@cagov/wordpress-to-github) instance; the repository that controls it is [here](https://github.com/cagov/services-wordpress-to-github-cannabis-ca-gov).

## Changes from previous state WordPress authoring

State sites run by the centrally managed WordPress team use the 3rd party plugin divi to create and customize their own layouts. There are many centrally created elements but site owners are free to make any customizations to these or design their own.

We are choosing to focus on custom Gutenberg blocks instead of divi for custom layouts on the cannabis site. We hope this will help with the following issues:
- The divi tool authoring experience has many accessibility problems, core Gutenberg and custom blocks that leverage that UI provide an accessible authoring experience.
- The divi tool comes with its own code weight, including javascript, css and additional DOM structure some of which cause accessibility violations for end users that have to be mitigated by the state engineers managing this platform. With custom Gutenberg blocks we have tighter control over the code delivered to site visitors so we can match our design system elements.

The choice to focus on custom Gutenberg blocks does not exclude divi as an option. It is still available for use on any specific page, post or even as an element on a page that also contains Gutenberg blocks.

## User testing authoring

We have run our two cannabis team stakeholders through our custom Gutenberg blocks editing process. They were able to edit the homepage using elements close to final designs. Feedback was positive about the usability of the experience. 

The custom Gutenberg blocks differ from other WordPress authoring approaches because they impose design constraints. Feedback on this was also positive some emphatically so because of authoring efficiency and visitor facing UI consistency.

## WordPress

Production WordPress environment is being setup

## Airtable

Content and components are being tracked in airtable

## Local development

In order to run WordPress locally with similar configuration to production site you'll need to run a WordPress install either with 
- <a href="https://www.mamp.info/en/mac/">MAMP<a>
or
- <a href="https://hub.docker.com/u/cawebpublishing">CAWeb docker image</a>

You'll also need:
- The latest version of the theme currently in the dev branch of <a href="https://github.com/CA-CODE-Works/CAWeb">theme repo</a>
- The divi theme (Check with Aaron, Chach or Danny)

When those are installed locally you can install the <a href="https://github.com/cagov/ca-design-system-gutenberg-blocks/releases">latest release<a> or main branch of our custom blocks plugin from the <a href="https://github.com/cagov/ca-design-system-gutenberg-blocks">blocks repo</a>

Then you will need the CSS overrides for the theme that Konstantin is developing. He is checking these into the <a href="https://github.com/cagov/cannabis.ca.gov/tree/main/src/css">canabis repo src/css</a>. You can apply these to your site by adding the file via the CAWeb options config custom css tab file insert and the manual file content into the textarea.

Also, in CAWeb options in the Utility Header tab make sure that only "Home Link" feature is turned on. That will display "State of California" text in the official header. The rest of the custom links in Utility Header tab need to be turned off.

Site logo can be added via CAWeb option in Page Header tab. (To obtain the site logo check with Konstantin or Adam).

You need to activate Google translate feature via CaWeb option in Google tab. Just select "standard" radio button.

To activate Google Search you need to open up Google tab in CAWeb option and enter "Search Engine ID". Also, you will need to add manual-caweb JavaScript code into the Custom JS "Manual JS" textarea. This script you can find in <a href="https://github.com/cagov/cannabis.ca.gov/tree/main/src">Cannabis repo src</a>. 

### Footer menu

When creating footer menu in CAWeb Options the first link should be ca.gov logo link. So, when creating that link in the "Navigation Label" field you need to add following code `<span class="sr-only">ca.gov</span>`, class "sr-only" will make sure that link's text will be invisible but readable but the screen readers.



Those steps will give your local environment a close approximation of production.