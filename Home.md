@xjm:

* This patch
* Rector D9 readiness insofar as is possible
* Converting the BIT_OR(COALESCE()) voodoo to proper logic, so that...
*  ...The rest of the queries could be replaced with proper D8 storage handlers
* Mitigating the configuration vs. content problem, since TAC rules are logically configuration entities, but they depend on taxonomy terms which are content. Views also has had to work around this problem and I can't remember if we ever finished the whole solution, so core architectural problem bonus there.
* (4) and (5) lead to config entities
* Rule types could be a plugin-based API

Oh included in (1) would be very carefully inspecting that the test coverage was ported properly, because an error in the ported logic == access bypass
