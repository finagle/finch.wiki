1. <s>Respond multiple content-types per coproduct endpoint (see [#575][575])</s> -- fixed in [#583][583]
2. Content-type negotiation based on `Accept` header (see [#510][510])
3. Accept multiple content-types per `body*` endpoint (see [#562][562] and [#335][335])
4. `finch-generic`, a standalone package providing generic derivation (see [#528][528])
5. JSON streaming request (see [#336][336] and [#557][557])
6. Figure out whether or not to keep `ValidationRule` (see [#513][513])
7. Better API for `io.finch.items` (see [#529][529])
8. Decode JSON directly from `Buf` (see [#511][511])
9. Better story for `Encode.*[Exception]` (see [#547][547])
10. ADT representing `Endpoint`s metadata (see [#581][581])
11. Reduce the performance gap between Finagle/Finch to 10% (see https://github.com/finagle/finch#performance)

[575]: https://github.com/finagle/finch/issues/575
[510]: https://github.com/finagle/finch/issues/510
[562]: https://github.com/finagle/finch/issues/562
[528]: https://github.com/finagle/finch/issues/528
[335]: https://github.com/finagle/finch/issues/335
[336]: https://github.com/finagle/finch/issues/336
[557]: https://github.com/finagle/finch/pull/557
[513]: https://github.com/finagle/finch/issues/513
[529]: https://github.com/finagle/finch/issues/529
[511]: https://github.com/finagle/finch/issues/511
[547]: https://github.com/finagle/finch/issues/547
[581]: https://github.com/finagle/finch/issues/581
[583]: https://github.com/finagle/finch/pull/583