# Data licenses and notices

These notices cover the business place data returned by Waypost Data's US Business Leads, Businesses Without Websites and US Business Leads by Website Technology tools, on every channel where they are offered (including APIs whose responses link here through a `dataLicenses` field).

## Sources

Business place data: contains data from the Overture Maps Foundation (overturemaps.org), Places theme.

- Data from Meta, Microsoft, PinMeTo, Krick, RenderSEO, DAC, BrightQuery, Birdeye, Uberall and OpenTravel Alliance. Available under [CDLA Permissive 2.0](https://cdla.dev/permissive-2-0/).
- Data from AllThePlaces. Available under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).
- Data from Foursquare. Available under the [Apache License 2.0](http://www.apache.org/licenses/LICENSE-2.0). Foursquare data was transformed to the Overture schema by Overture. Foursquare's notice, with our notice of changes, follows.

Website technology data (US Business Leads by Website Technology): Waypost Data's own scan of the businesses' public websites.

## Foursquare notice

> © 2026 Foursquare Labs, Inc. All rights reserved.
>
> The Foursquare OS Places dataset (the “Data”) is licensed under the Apache License, Version 2.0 (the “License”). You may not use, modify, or distribute the Data except in compliance with the License.
>
> As set forth more fully in the License, if you use, modify, or distribute the Data, you must:
> – provide recipients with a copy of the License.
> – if applicable, include prominent notices to the extent you’ve changed the Data.
> – preserve attribution to Foursquare, including preserving the full content of this NOTICE.txt file.
>
> To ensure appropriate attribution to Foursquare, we recommend the following:
> – if using/distributing the Data in flat file form as-is or after making changes/modifications: include this NOTICE.txt file, which may be modified to include an additional notice of your changes/modifications, if any.
> – if using/distributing the Data in API form as-is or after making changes/modifications: include a copy of the content from this NOTICE.txt file prominently in your developer documentation for such API, which may be modified to include an additional notice of your changes/modifications, if any.
>
> You may obtain a copy of the License at: http://www.apache.org/licenses/LICENSE-2.0. Unless required by applicable law or agreed to in writing, the Data distributed under the License is distributed on an “AS IS” BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
>
> See the License for the specific language governing permissions and limitations under the License.

## Notice of changes (Waypost Data)

- We select US businesses in chosen categories.
- We drop permanently closed places and places with neither a website nor a phone.
- We normalize addresses and phone numbers.
- We remove personal and other companies' email addresses.
- We add chain, state and web presence fields, and the technology found on each business's website.

Changes are made each month to the current Overture release named in each row's `dataRelease`.

## Which rows came from which source

On Apify and RapidAPI, each row lists its own sources and licenses (`sources`, `licenses`, `attribution`). Responses that do not carry those fields link to this page instead; every row there may contain data under any of the licenses above.

Questions: support@waypostdata.com
