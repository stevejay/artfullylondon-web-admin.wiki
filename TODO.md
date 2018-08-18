- Make the Tag component change
- Add [lighthouse](https://developers.google.com/web/tools/lighthouse/) to CI? ([guide here](https://offbyone.tech/lighthouse-circleci/))
    - https://github.com/ebidel/lighthouse-badge
    - icons in manifest at least 192px for user to be prompted to install webapp. (512px for custom splashscreen)
    - bold green text headings have color contrast issue
    - add 'no crawl' robots.txt
- Once Cypress lands the rewritten network layer mocking, rework the e2e tests to use it. Also try again programmatically logging into the app in each test.
- If I run reg suit locally against a custom config file, it doesn't seem to pick up that config file command line arg. So I have to run it like so, replacing the two `!!REPLACE!!` placeholders (and the final command is available as `yarn screenshot:local`):
```bash
export REG_SUIT_CLIENT_ID=!!REPLACE!!
export REG_SUIT_S3_BUCKET=!!REPLACE!!
rm -r __screenshots__/* && yarn screenshot && reg-suit sync-expected && reg-suit compare
    - However, there are anti-aliasing issues between platforms so images get flagged locally as changed when they actually are logically identical :/
```
- Add in field-level subscription for final form, e.g.:
```
  { // FieldSubscription: the list of values you want to be updated about
    active: true,
    dirty: true,
    touched: true,
    valid: true,
    value: true
  }
```
- When Storybook v4 is release, I can use the withViewport decorator to set viewports for individual stories:
```js
import { withViewport } from "@storybook/addon-viewport";
...
.addDecorator(withViewport("iphone6"))
```
- [Good idea](https://zach.codes/handling-client-side-app-updates-with-service-workers/) of checking for sw update on router navigation
- This looks a very interesting addition to final form: https://www.npmjs.com/package/react-schema-final-form
- Add `yarn audit` when it is released.
- React error boundaries.
- Circle CI:
  - linting
    https://groundberry.github.io/development/2017/06/11/create-react-app-linting-all-the-things.html
- Grommet
  - Upgrade from v2 beta to v2 rc when it is released.
- Remove unused packages (mainly dev dependencies: jest-styled-components; ...).
- Improve this readme.
- Date FNS v2:
  - The alpha docs for it are [here](https://date-fns.org/v2.0.0-alpha.11/docs/parse).
- create-react-app v2:
  - I Might be able to use `jest-puppe-shots` when create-react-app upgrades to Jest v23.
  - It will support the ability to preprocess queries using graphql-tag/loader, but I'll have to see if Storybook picks it up.
- Look into something like this: https://github.com/Decisiv/styled-components-modifiers
- Use flow enums for the types?
- Why no descriptionCredit on almeida and british libary/museum pics?
- I'll need to use mapbox-gl but it is a huge library - use [react-loadable](https://github.com/jamiebuilds/react-loadable) to include it only on the venue and event edit pages.
- Look into https://www.graph.cool/
- Look into https://onsen.io/react/ (6,650 stars)
- Look into https://react.semantic-ui.com/ (7,623 stars)
- Look into https://ant.design/ (32,260 stars)
- Look into [material ui](https://github.com/mui-org/material-ui) (39,435 stars)
- Look into [smooth-ui](https://www.npmjs.com/package/smooth-ui) (679 stars)
- Look into [zendesk](https://garden.zendesk.com/react-components/)(314 stars)
- Look into [shopify polaris](https://polaris.shopify.com/components/component-status) (1,681 stars)
- Look into [auth0 cosmos](https://auth0-cosmos.now.sh/docs/#/component/badge) (237 stars)
- Look into [blueprint](https://blueprintjs.com/) (10,473 stars)
- Starting point css styles: [skeleton](http://getskeleton.com/)
- Look into [reactivesearch](https://opensource.appbase.io/reactive-manual/), a react UI library for Elasticsearch
- Gov.uk accessibility: https://github.com/alphagov/govuk-frontend/
- Container (data fetching), Handler, Presentation? Although DA mentions data _and_ behavior for containers.
- Think about creating a general final-forms error form component, like this one:
```js
const Error = ({ name }) => (
  <Field
    name={name}
    subscription={{ touched: true, error: true }}
    render={({ meta: { touched, error } }) =>
      touched && error ? <span>{error}</span> : null
    }
  />
)
```
- [Gatsby vs. nextjs](https://www.gatsbyjs.org/blog/2017-10-03-smartive-goes-gatsby/)