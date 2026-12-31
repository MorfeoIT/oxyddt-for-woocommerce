# Changelog

Every notable change, newest first. The `readme.txt` changelog is what users
read; this one is for whoever works on the plugin.

## [Unreleased]

## [0.2.2]

### Added

* **`self-update.php`: updates from oxywp.com.** The `Update URI` header hands the question to `update_plugins_oxywp.com`, and takes the plugin out of what WordPress asks WordPress.org. The file is generated from the family template (sito-oxysoft, `strumenti/aggiornatore-plugin/`): edit the template, never the copy. A build for the directory leaves the file and the header out.

### Changed

* **masterminds/html5 2.10.1 → 2.15.1** (dependency of dompdf). `composer audit --locked --no-dev` is clean again.
* **`load_plugin_textdomain()` on `init`.** Needed below WordPress 6.7 for the language files shipped in the package.
* Tested up to WordPress 7.2, WooCommerce 11.4.

## [0.2.1]

### Fixed

* **Services register on `init`, priority 0, no longer at `plugins_loaded`.** The
  tabs carry translated labels, and asking for a translation before WordPress
  knows the language makes it log a notice on every admin page. `oxyddt_init`
  moves with them, so an add-on's own tabs are cured by the same change;
  `oxyddt_register_services` stays where it was.
* **The register sorts on an index again.** Its default order is by document
  date, and no index started at that column: `status (status,document_date)`
  begins at a column the unfiltered register never constrains, so every page of
  it sorted the whole table. Schema version 5 adds `document_date
  (document_date,id)`. Nothing about what the register shows changes; on a shop
  with a few hundred notes nothing visible changes either, which is exactly why
  it was worth fixing before there were tens of thousands.

### The rest of the specification, for the free plugin

* **Prices, when a shop wants them.** Off by default, because a delivery note is
  not an invoice and most of them are handed to a courier. On, and every line
  carries its unit price and amount and the document a total, net of tax. The
  figures were already recorded on every line; this only decides what is printed,
  and never changes a document already issued.
* **A shop's own reasons for transport**, added to the nine built in. Written as
  words and given a code, or with a code of your own before a vertical bar —
  because the register filters by code and a code has to survive a change of
  wording. Removing one never changes a document that was issued under it.
* **Carriers you use often**, offered beside the field rather than instead of it:
  the courier used once this year is still typed straight in.
* **Copies on the email**: Cc and Bcc, separated however they were pasted. The
  log records the copies openly and counts the blind ones without naming them.
* **Delivery notes on WooCommerce's own emails**, for the emails a shop names and
  no others. Only issued documents: a draft has no number, and a cancelled one
  says on its face that it is void. Off until somebody asks — it is the only
  place in the plugin where a file leaves the shop because a status changed.
* **A document that covers several orders can no longer be quietly mutilated.**
  The editing screen builds its quantities from one order, so it now shows such a
  document and refuses to save it instead of keeping one order's goods and
  dropping the rest. The schema has always allowed those documents, so this is
  not about any add-on: it is about what that screen can honestly do.

### Sprint 8 (part) — the bench, and Italian

* A test bench: a clean WordPress with only WooCommerce
  and plugin-check on it, and the plugin installed the way a release is built.
  Twenty-four checks of a working day pass there, and **Plugin Check reports no
  errors**.
* `Tested up to: 7.0` and `WC tested up to: 11.0` — written after the plugin ran
  on those versions, not before.
* The translation template, and **Italian**: 212 strings in the words a warehouse
  already uses — causale del trasporto, porto franco, colli, aspetto esteriore
  dei beni, sezionale.
* The bench found that the `.htaccess` protecting the PDF archive does nothing on
  a host with nginx in front, which is most of them. The code now says what each
  defence is worth, and `oxyddt_archive_directory` lets a shop move the archive
  out of the document root.

### Sprint 7 — proving it

* **Concurrency, for real.** `scripts/concurrency-check.php` starts twelve
  processes, has them all wait for the same instant, and sends them at one
  counter for twenty-five numbers each. It then checks the three hundred numbers
  are exactly 1..300, once each. It runs in CI on every push, and the SQL it
  runs comes from the same class the plugin uses, so it proves the real thing.
* **HPOS, both ways.** The whole integration suite runs twice: once with orders
  in the posts table, once with the high-performance tables. A test asserts the
  environment is the one that was asked for, so a green "hpos" run cannot
  quietly be a second posts run.
* **Security, written as attempts.** Climbing out of the uploads directory,
  loading a template that is not a template, ending a SQL string from the search
  box, being a customer with a browser — each one is a test, and the assertion
  is what happens instead. Plus: no endpoint is registered for logged-out
  visitors, and a PDF link is signed for one document rather than for the action.
* **Performance, counted in queries rather than seconds.** A page of the
  register costs the same number of queries with five documents as with thirty;
  the box on an order costs the same with three delivery notes as with fifteen.
  A stopwatch on a CI runner measures the runner; N+1 is what actually arrives.

### Sprint 6 — the register, and the box on the order

* WooCommerce → DDT opens on the register: number, date, customer, order, place
  of delivery, reason, carrier, state and the PDF, newest first.
* Filters for the questions people actually ask — the delivery notes of March, a
  range of numbers for the accountant, everything sent by one carrier, only the
  cancelled ones — and a search over the three things somebody has in their hand:
  a number, a customer's name, an order.
* The filters are a GET form, so a filtered register is a link somebody can send
  to a colleague. Turning the page keeps them.
* Every filter is read once into a value object that fixes its shape — a page of
  at least one, a month between one and twelve, a sort column from a list of two
  — and the query trusts nothing else.
* The order box now says how many lines are complete as well as how many pieces
  have gone: nine of ten pieces sent can still be four lines short.

### Sprint 5 — the PDF, the download, the email

* A4 delivery note rendered by a bundled dompdf, with the shop's logo embedded
  from disk. Remote fetching is switched off in the engine: the page is built
  partly from what a customer typed, and a document that could fetch URLs while
  rendering is a server-side request forgery with extra steps.
* The PDF is rendered once when the document is issued and archived with its
  SHA-256. Everything afterwards reads that same file, so the shop's copy and
  the customer's are the same copy. A file that has gone missing is rebuilt from
  the snapshot, and the register says so.
* Downloads go through an endpoint that checks a capability and a nonce. The
  archive directory carries an .htaccess, a web.config and an index.php, and
  every filename ends in twenty random characters — but the endpoint is the part
  that actually decides.
* Printing is the same endpoint served inline, not a second layout to keep in
  step with the first.
* Manual email with the PDF attached, addressed to the customer as the document
  froze them, with a subject and body a shop can rewrite through a filter.
  Automatic sending stays out of the free plugin on purpose.
* The whole page comes from `templates/pdf/document.php`, which a theme replaces
  by putting its own at `oxyddt/pdf/document.php`.

### Sprint 4 — numbering, issuing, immutability, cancelling

* Numbers are handed out by the database, not by PHP: one `UPDATE … SET
  next_number = LAST_INSERT_ID(next_number) + 1` per document, which MySQL
  serialises with a row lock. Two people pressing Issue in the same second get
  125 and 126.
* If a number is refused by the unique index anyway — somebody else got there
  first — the whole issue is retried with the next one. Never a duplicate; at
  worst a hole, and a hole is explainable.
* A number belongs to the year printed on the document, not to the day somebody
  pressed the button: one dated the 31st of December and issued on the 2nd of
  January counts against the old year.
* Issuing validates first and numbers second, so a draft that is not ready never
  spends a number.
* Cancelling keeps the number, records who and why, and gives the goods back to
  the order. A cancelled number is never handed out again.
* A numbering tab of its own, behind its own capability: where the count starts,
  how it is written, whether it resets in January, and a preview of the next one.

### Sprint 3 — creating from an order, what is left, partial fulfilment

* The calculation the product is bought for: ordered, already sent, held by
  another draft, still available — per order line, in plain PHP, with a test for
  every branch.
* A cancelled delivery note gives its quantities back to the order. A draft
  holds them without sending them. A draft being edited does not count against
  itself.
* The screen: one table, opening with the whole remainder filled in, and a
  header for the date, the reason for transport and the carrier.
* Asking for more than the order has left is refused, naming the line and what
  was available, unless the user is allowed to override it.
* A box on the order screen — what has gone out, every delivery note so far, and
  the button that starts the next one. It follows whichever screen the shop's
  orders live on, so it works with the high-performance order tables and without.

### Sprint 2 — the document, the orders it draws on, the customer it froze

* The document model: draft, issued, cancelled, and an issued one that refuses
  every change rather than being asked politely not to.
* Three tables. The unique key on (series, year, sequence) makes "never two
  documents with the same number" a fact about the database; the sequence
  columns are nullable so that a shop can hold any number of unnumbered drafts.
* Snapshots of the sender, the recipient and the destination, stored as JSON on
  the document. An order edited afterwards, or a shop that moves, does not
  rewrite a delivery note that has already been printed.
* Lines carry the order and order line they fulfil, which is what sprint 3 sums
  to work out what is still owed.
* A draft built from a WooCommerce order through WooCommerce's own CRUD, with
  filters for the Italian VAT and tax-code fields every checkout plugin stores
  under a different key.

### Sprint 1 — bootstrap, schema, sender, capabilities

* The plugin boots only with WooCommerce 8.2 or later, and says why when it does
  not.
* HPOS and block checkout compatibility are declared to WooCommerce.
* A numbered, idempotent migrator, with the audit log as its first table.
* Seven capabilities, granted per role and re-granted when the map changes.
* The sender: company details, addresses, VAT number and codice fiscale with
  their real check digits, logo, and a separate shipping origin.
* One admin page under WooCommerce, with tabs, holding the settings.
* An append-only audit log, written to from the first settings change.
* Deleting the plugin removes nothing unless the shop asked for it.
