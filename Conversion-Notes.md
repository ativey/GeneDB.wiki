# Aim

To update the GeneDB codebase to Spring Boot 2.1, Java 11 etc. This will also provide an opportunity to clean up a lot of the database handling code.


## Basic Plan
The existing tests are as obsolete as the codebase itself. So we'll going to break it into pieces and put them back together, based on having done this once already.

1. Create a blank Spring Boot project and commit.
2. Move the main src code into this framework
3. Get this code to largely compile
* Fix imports
* Fix logging
* Add missing JARS conservatively
* Comment out XStream code - use Jackson if still necessary
* Fix Lucene code due to API changes
* Fix some Hibernate code - not all as some can be deleted
4. Move in web content




***
### XStream references
* org.genedb.top.web.mvc.model.FeatureDTO
* org.genedb.top.web.mvc.model.FeatureCvTermDTO
* org.genedb.top.web.mvc.model.DbXRefDTO
* org.genedb.top.web.mvc.model.TranscriptDTO
* org.genedb.top.web.mvc.controller.DbController
* org.genedb.top.querying.tmpquery.TopLevelFeaturesQuery
* org.genedb.top.db.domain.objects.InterProHit
* org.genedb.top.db.domain.objects.DatabasePolypeptideRegion
