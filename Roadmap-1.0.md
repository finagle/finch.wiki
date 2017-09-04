1. <s>Respond multiple content-types per coproduct endpoint</s> (see [#575][575], [#583][583], and [#794][794])
2. Content-type negotiation based on `Accept` header (see [#510][510])
3. Accept multiple content-types per `body*` endpoint (see [#562][562] and [#335][335])
4. <s> `finch-generic`, a standalone package providing generic derivation</s> (see [#528][528])
5. <s>JSON streaming request</s> (see [#336][336], [#557][557], and [#812][812])
6. Figure out whether or not to keep `ValidationRule` (see [#513][513])
7. Better API for `io.finch.items` (see [#529][529])
8. <s>Decode JSON directly from `Buf`</s> (see [#511][511])
9. Better story for `Encode.*[Exception]` (see [#547][547], [Finch No Exceptions](https://gist.github.com/vkostyukov/6192a5280e485661d3d5f88dd5899f54))
10. ADT representing `Endpoint`s metadata (see [#581][581])
11. <s>Reduce the performance gap between Finagle/Finch to 10% (see https://github.com/finagle/finch#performance)</s>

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
[794]: https://github.com/finagle/finch/pull/794
[812]: https://github.com/finagle/finch/pull/812