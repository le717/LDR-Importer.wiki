# v1.3.2 #
### Released 14 May, 2016 ###

* Add new module to handle parsing and management of LDraw-defined colors
* Add new import option: Use Alternate Colors. When checked, color definitions in LDCfgalt.ldr are used. Reference: http://www.ldraw.org/article/547
* Improve algorithm to generate more uniform gaps between bricks (contributed by @BertVanRaemdonck)
* Fix critical bug that would halt import if a a model or part that was too small to contain the !`LDRAW_ORG META` command