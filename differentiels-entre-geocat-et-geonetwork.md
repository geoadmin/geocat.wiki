en dehors de web ui, comparaison version de geocat du 24 10 avec tag geonetwork 3.4.4  (22 10).

Manquants dans geocat (dont pas encore reportés):

md1. Nouveau système de gestion de versions / refactor autour de système de gestion versions -> certains schemas peuvent imposer une version de geonetwork minimale à leur utilisation -> pas impactant

md2. Langue de la gui exprimée sur deux caractères -> 4b1cfae728780ad5dbf8b9dd48a19f4389a32e47, probablement impactant

md3. Workaround pour permettre l'accès à des pages aux crawlers, (#2873), peut-être impactant car peut-être en lien avec pr1.

md4. Patch pour ie6 dans HttpServiceRequest ???

md5. be1a55f7297eebc0b6d149b4ebd52fb2e7df0d1e -> Workflow / Fix invalid links in email. (#2949)

md6. de19bf7e1b5f6384676c785ba8d3608ba8f41e4c -> Lucene optimizer - instantiate variables in ctor regardless of wheter the process is enabled or not (see #2771)

md7. d58c261bfbb4cbdc48863ed0144bc47c545b4525 -> [BP] Throws a more legible exception when region is not found (#3069), Backport of 2da2ef5. 

md8. bc27ecca1e12e114bfa19f34e61369c58c48c1c4 -> Refactor JsonDatabaseMigration to make it easier to use  * This refactor make possible to implement a JsonDatabaseMigration only defining the setting name and the list of JSON fields to update/modify.

md9. 366132001f734f059907abf2a75994e1e7d853f8 -> Fix #3104: apply csw-brief.xsl to Transaction response

md10. e1e420756876a8eb5756ac670211b4d1ff143cb0 -> Refactoring applyElementSetName in CSW

md11. 29f8c73dd83a560d2d20dc8da374217e0109aa02 -> [BP] OutOfMemoryError when listing groups using service admin.group.list (#3079)

md12. debda1639cdcf1d2f69bd6be6d27268bd2a1142c -> apache 2.6 isNumeric("") return true, geocat using quick fix

md13. c914bf47fc6b6e33350e25a0f63ac142a65522de -> Harvester / OGC WxS / Add build from template for service record.

md14. 6aebc4bd852e3194f71a914ad6ebc169a5e973af -> User-feedback functionality (#2419) ??? on a pas la dernière version.

md15. b048c8f39709e271349eadde4e3d74ed083eb42b -> Metadata editor - INSPIRE view - Add INSPIRE themes button doesn't work as expected with the INSPIRE themes thesaurus created from INSPIRE Registry option #2882. (#2966)

md16. pas de schema iso19110 dans geocat ?????????

md17. 3657cdec40d6cc5c97ee8ec543505c0341ab0a92ISO19139 -> Lost of view hideTimeInCalendar attribute to hide the time part in date xslt templates #3136

md18. 57b3ac21cc867ec47d2b0d182707ba24de4f1946 -> Layers created by the wizard editor were not considered. Wider definition of protocol and layer name to cover those cases.

md19. 5988e7d71b1f1711dbe18dbba927fb99f567afe5 -> GeoPublisher / wrong html metadatalink posted to geoserver #2970. (#2980)

md20. 3ad441cae97ed1589902181be7b2512287d90c9e -> Upload thesaurus error - permission denied #3131 (#3135)

md21. a118a39965ef4e96fff1750cc4d00a0785d61db4 -> Editor / CRS search is case sensitive #2971. (#2972)

md22. traductions slovaques

+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

Pas/plus/pas encore (pas en 3.4.4 mais déjà sur master) reportés goté geonetwork:

pr1. Faille de sécurité/bug avec des contagions/fuite entre session utilisateur -> 
08720ee63d16d3c765f18a91c3ed43525391634c (geocat est monitoré et potentiellement interrogé par un crawler toute les minutes).

pr2. 08e1d8abf2883a5055da809e2e8277a499aa417b, bug harvester de répertoire, synchronisation repertoire/bd (effacement de metadonnées).

pr3. sytème de gestion des xlinks geocat 

pr3.1 dont mots clés ? 7d1a5b08a23e398c4df85b18905f54866d9ed4d0

pr4. 6ed5b9adca450779b892aeb36d4024147d56ad2c, tentatives de debug lors de recherche de deadlock, à démonter !

pr5. 8a82e08b20b2c1ccce4e9ee0469056f1fea31361, c'est rustique, je suis probablement le seul à l'utiliser, "raw query xml" dans les batchs quand admin mais ca peut permettre de requéter l'index.

pr6. 0820c64903428afa1836e3e2873cc5848d296671, logo pour les pdfs.

pr7. système de dépublication de métadonnées, (état rouge, gris et vert, url, etc...)

pr8. 98ff6702fe01b947594bed8fe3e95fc7437fd6c7, fixed available user lists when transferring records as useradmin

pr9. fix pour https://jira.swisstopo.ch/browse/MGEO_SB-314 et refactor dans le cadre du ticket

pr10. 6b2b1562b52f223019c2a217a647d8ccb531933c, cookie secure flags are now set when instructed in the session config

pr11. 82712d120dcf38a3dfa60f33bc1074338e74e6da, (gn) Directory / prevent locale from breaking bouding box generation in XSL

pr12. b5407aa97c2546a36b28c221921e5683455ca5b8, unification gestion port http et https jusqu'à csw, à démonter ???

pr13. orm pour stockage en base des publication/dépublication de metadonnées, org.fao.geonet.domain.geocat.PublishRecord.java

pr14. ec6400de9350f4ccdd0aa7d18ccfdb6f618b83b8, Add geocat AAP CSV report

pr15. package geoserver dans système packaging (geocat installer) et submodule geoserver -> à demonter ?

pr16. d98725efcfd35e6c90f1d91344084dfc0d8e7f14, Add script to download MD from S3 bucket, mif harvester

pr17. 83677a8b045bd687e6259692684d3a5e247f9538, xpath have to be urlencoded as they contain [2] for example

pr18. gestion des topics avec catégories et sous catégories

pr19. support du gm03, iso19139.che

pr20. dac4d17c0f140ee0d01df60f8c5d6e94bf4f2dec, have to attach filter to service even at creation time, quick fix, should need refactor 


Pour info:

Geocat specific services
    <service name="unpublish.invalid.metadata">
      <class name=".kernel.unpublish.UnpublishInvalidMetadataJobService" />
    </service>

    <service name="unpublish.report.xml"  contentType="text/xml; charset=UTF-8">
      <class name=".kernel.unpublish.UnpublishInvalidMetadataReport"/>
    </service>
    <service name="unpublish.report.csv">
      <class name=".kernel.unpublish.UnpublishInvalidMetadataReport"/>
      <output sheet="../xslt/geocat/unpublish-report.xsl" contentType="text/csv; charset=UTF-8"/>
    </service>
    <service name="unpublish.report.html">
      <class name=".kernel.unpublish.UnpublishInvalidMetadataReport"/>
      <output sheet="../xslt/geocat/unpublish-report-html.xsl" contentType="text/html; charset=UTF-8"/>
    </service>

    <service name="aap.report.csv">
      <class name=".geocat.services.aap.AapMetadataReport"/>
      <output sheet="../xslt/geocat/aap-report-csv.xsl" contentType="text/csv; charset=UTF-8"/>
    </service>

    <service name="gm03.xml" type="xml">
      <class name="org.fao.geonet.api.gm03.Gm03Service">
        <param name="xsl" value="WEB-INF/data/config/schema_plugins/iso19139.che/convert/ISO19139CHE-to-GM03.xsl" />
        <param name="xsd" value="WEB-INF/data/config/schema_plugins/iso19139.che/GM03_2_1.xsd" />
      </class>
    </service>

    <service name="gm03small.xml" type="xml">
      <class name="org.fao.geonet.api.gm03.Gm03smallService">
        <param name="xsl" value="WEB-INF/data/config/schema_plugins/iso19139.che/convert/ISO19139CHE-to-GM03small.xsl" />
        <param name="xsd" value="WEB-INF/data/config/schema_plugins/iso19139.che/gm03small.xsd" />
      </class>
    </service>
    <service name="md.viewer">
      <documentation>View a metadata record using one of the formatters</documentation>
      <output sheet="../xslt/ui-metadata/view/formatter-viewer.xsl">
        <xml name="i18n" file="xml/i18n.xml"/>
      </output>
    </service>

End geocat

