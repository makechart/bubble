# Change Logs

## v0.0.12

 - add style presets ( `mod.styles` ): default, ring ( 環狀分組 ), grid ( 格狀分組 ), values ( 只標數值 ), names ( 只標大泡泡 ), minimal ( 極簡 )
 - fix bug: the `select` event had no `data`. the clicked element is a wedge ( `path.data` ), whose bound data didn't carry the raw row, so the base's data accessor got nothing. every wedge now carries `_raw`, the whole original row
 - sync `pkg.version` in the module with `package.json`


## v0.0.11

 - fix bug: colors depended on how many times the chart was drawn ( the legend, in a different order than the marks, took colors first, and setting the palette reset that only on the first draw ), so the editor and the shared page could color categories differently. colors are now assigned in data order ( first appearance gets the first color ). snapshots updated


## v0.0.10

 - specify the `@makechart/base` version in `extend` ( `^0.2.2` ), instead of always loading the latest base ( main )


## v0.0.9

 - pin `d3-force-boundary` to 0.0.3 ( it was unversioned, so the latest was loaded; 0.0.3 is what was loaded already, layout unchanged )
 - devDependencies: @makechart/viewer ^0.0.8 ( every case checks mod.tabinfo ), refresh the test snapshots ( they were taken with d3-force 3.0.1 / d3-force-boundary 0.0.2 from node_modules, now the declared versions are loaded )

## v0.0.8

 - add `tabinfo`: descriptions ( en / zh-TW ) of the config sections, shown on the section tabs in the makechart style panel ( needs @plotdb/chart >= 3.17.0 )

## v0.0.7

 - add `desc` ( en / zh-TW ) to the config items, shown under the label in the makechart style panel

## v0.0.6

 - extend the lite base ( `@makechart/base` `lite/index.html`, no d3 ): needs `@makechart/base` >= 0.2.0
   and `@plotdb/chart` >= 3.7.0
   d3 is replaced by `d3-hierarchy`, `d3-force` ( with `d3-dispatch`, `d3-quadtree`, `d3-timer` ) and `d3-force-boundary`
   transitions run on `chart.anim`, so animation can be recorded frame by frame ( `anim.manual` / `step` )
 - add test cases ( `test/index.ls`, run with `npm test` via `@makechart/viewer` )


## v0.0.5

 - add d3-force-boundary dependency
 - ensure accessing unit with an existed object


## v0.0.4

 - enforce maximal radius based on canvas size to prevent overflow
 - tweak force dynamics
 - support `trim` config with amount of entries to keep in label config
 - fix bug: label should apply `label.font.size` instead of `font.size`


## v0.0.3

 - add minimal radius (in pixel)


## v0.0.2

 - remove unused `radius` since it's not correct anyway
 - add `none` option for label mode.
 - align label based on enabled mode
 - support different force layout anchor points
 - support bubble max radius limitation (based on canvas size)
 - improve performance by setting visibility to hidden for a text label if it's transparent


## v0.0.1

init release
