Adaptation des métadonnées ISO 19139 pour faciliter la transformation en DCAT.


# Introduction

Le présent document vise à établir une liste de préconisations sur la structuration des fiches de métadonnées ISO 19139 permettant d'assurer que leur transformation en DCAT par le [XSLT GeoDCAT-AP v2.0](https://github.com/SEMICeu/GeoDCAT-AP) préserve les métadonnées essentielles pour [data.gouv.fr](https://www.data.gouv.fr/fr/).

Ces préconisations s'appuient autant que possible sur les règles et recommandations du [guide technique INSPIRE](https://github.com/INSPIRE-MIF/technical-guidelines/blob/main/metadata/metadata-iso19139/metadata-iso19139.adoc) et du [guide de saisie du CNIG](https://cnig.gouv.fr/IMG/pdf/guide-de-saisie-des-elements-de-metadonnees-inspire-v2.0-1.pdf). Des restrictions supplémentaires peuvent cependant découler de la transformation GeoDCAT-AP v2.0 elle-même, qui ne prend pas toujours en considération toutes les possibilités offertes par le guide technique.

Les préconisations sont minimalistes, c'est-à-dire qu'elles ne reprennent pas les contraintes qui ne sont pas absolument nécessaires au bon déroulé de la transformation, quand bien même leur respect s'impose et présente une utilité par ailleurs. Pour l'heure, seul un petit nombre d'éléments de métadonnées jugés prioritaires a été considéré. De nouvelles préconisations sont susceptibles d'être ajoutées à mesure de l'avancée des travaux pour l'intégration des métadonnées INSPIRE dans data.gouv.fr.


# Recommandations

## Veiller à ce que les jeux de données soient reconnaissables comme tels

### Préconisations

La fiche de métadonnées doit contenir un élément `gmd:hierarchyLevel/gmd:MD_ScopeCode` avec un attribut `codeListValue` valant `"dataset"`, `"series"` ou `"nonGeographicDataset"`.

Exemple :

```xml
<gmd:MD_Metadata xmlns:gmd="http://www.isotc211.org/2005/gmd">
  ...
  <gmd:hierarchyLevel>
    <gmd:MD_ScopeCode codeListValue="dataset" codeList="http://standards.iso.org/iso/19139/resources/gmxCodelists.xml#MD_ScopeCode">dataset</gmd:MD_ScopeCode>
  </gmd:hierarchyLevel>
  ...
</gmd:MD_Metadata>
```

### Références

Le [guide technique INSPIRE](https://github.com/INSPIRE-MIF/technical-guidelines/blob/main/metadata/metadata-iso19139/metadata-iso19139.adoc#3111-resource-type) impose la présence de cet élément, avec la valeur `"dataset"` ou `"series"` pour `codeListValue`.

> **TG Requirement 1.1: metadata/2.0/req/datasets-and-series/resource-type**
>
> The resource type shall be declared as "dataset" or "series" using the first `gmd:hierarchyLevel` child element of `gmd:MD_Metadata`. The `gmd:hierarchyLevel` shall contain a `gmd:MD_ScopeCode element`.

Cette obligation est reprise dans le [guide de saisie du CNIG](https://cnig.gouv.fr/IMG/pdf/guide-de-saisie-des-elements-de-metadonnees-inspire-v2.0-1.pdf#%5B%7B%22num%22%3A50%2C%22gen%22%3A0%7D%2C%7B%22name%22%3A%22XYZ%22%7D%2C68%2C415%2C0%5D).


## Présenter des identifiants de jeux de données exploitables

### Préconisations

Il est conseillé de représenter les identifiants de ressource unique avec un élément `gmd:citation/gmd:CI_Citation/gmd:identifier/gmd:MD_Identifier/gmd:code/gco:CharacterString`.

Exemple :

```xml
<gmd:MD_Metadata xmlns:gmd="http://www.isotc211.org/2005/gmd" xmlns:gco="http://www.isotc211.org/2005/gco">
  ...
  <gmd:identificationInfo>
    <gmd:MD_DataIdentification>
      <gmd:citation>
        <gmd:CI_Citation>
          ...
          <gmd:identifier>
            <gmd:MD_Identifier>
              <gmd:code>
                <gco:CharacterString>https://registry.gdi-de.org/id/de.ni.land.geobasisdaten/a6ff0d48-a557-4267-930d-a5b646e4787b</gco:CharacterString>  
              </gmd:code>
            </gmd:MD_Identifier>
          </gmd:identifier>
          ...
        </gmd:CI_Citation>
      </gmd:citation>
      ...
    </gmd:MD_DataIdentification>
  </gmd:identificationInfo>
  ...
</gmd:MD_Metadata>
```

Si un élément `gmd:citation/gmd:CI_Citation/gmd:identifier/RS_Identifier` est utilisé, alors la concaténation des valeurs de ses propriétés `gmd:code` et `gmd:codeSpace` doit produire une URI valide.

Exemple :

```xml
<gmd:MD_Metadata xmlns:gmd="http://www.isotc211.org/2005/gmd" xmlns:gco="http://www.isotc211.org/2005/gco">
  ...
  <gmd:identificationInfo>
    <gmd:MD_DataIdentification>
      <gmd:citation>
        <gmd:CI_Citation>
          ...
          <gmd:identifier>
            <gmd:RS_Identifier>
              <gmd:code>
                <gco:CharacterString>a6ff0d48-a557-4267-930d-a5b646e4787b</gco:CharacterString>
              </gmd:code>
              <gmd:codeSpace>
                <gco:CharacterString>https://registry.gdi-de.org/id/de.ni.land.geobasisdaten</gco:CharacterString>
              </gmd:codeSpace>
            </gmd:RS_Identifier>
          </gmd:identifier>
          ...
        </gmd:CI_Citation>
      </gmd:citation>
      ...
    </gmd:MD_DataIdentification>
  </gmd:identificationInfo>
  ...
</gmd:MD_Metadata>
```

### Références

Le [guide technique INSPIRE](https://github.com/INSPIRE-MIF/technical-guidelines/blob/main/metadata/metadata-iso19139/metadata-iso19139.adoc#3121-unique-resource-identifier) requiert que l'identifiant du jeu de données soit une URI encodée sous la forme d'un élément `gmd:citation/gmd:CI_Citation/gmd:identifier/MD_Identifier/gmd:code` ou, comme le permet [ISO 19139](https://standards.iso.org/iso/19139/Schemas/gmd/referenceSystem.xsd), d'un élément `gmd:citation/gmd:CI_Citation/gmd:identifier/RS_Identifier/gmd:code`.

> **TG Requirement 1.3: metadata/2.0/req/datasets-and-series/dataset-uid**
>
> A unique identifier shall be given for each described dataset or data sets series. This identifier shall be a URI consisting of a namespace uniquely identifying a naming context governed by an identifier authority, and a code unique within this namespace.
>
> The identifying URI shall be encoded using `gmd:citation/gmd:CI_Citation/gmd:identifier/*/gmd:code` element with a Non-empty Free Text Element content.
>
> The multiplicity of this element is 1..\*.

Il recommande cependant fortement d'utiliser la première forme et ainsi de ne pas séparer l'espace de nommage du reste de l'URI.

> **TG Recommendation 1.2: metadata/2.0/rec/datasets-and-series/use\_md\_identifier**
>
> It is strongly recommended to use the `MD_Identifier` instead of the the `RS_Identifier` type and to encode the complete URI in the code element.

Le [guide de saisie du CNIG](https://cnig.gouv.fr/IMG/pdf/guide-de-saisie-des-elements-de-metadonnees-inspire-v2.0-1.pdf#%5B%7B%22num%22%3A56%2C%22gen%22%3A0%7D%2C%7B%22name%22%3A%22XYZ%22%7D%2C68%2C467%2C0%5D) recommande également la première forme.

L'encodage de la valeur de `gmd:code` avec un élément `gco:CharacterString` et non `gmx:Anchor` est une restriction imposée par la seule transformation GeoDCAT-AP v2.0.


## Rendre les distributions identifiables

### Préconisations

Pour qu'une distribution ISO soit traitée comme une distribution DCAT (propriété `dcat:distribution`) et non comme un document (propriété `dcat:landingPage` ou `foaf:page`) lors de la transformation, il faut :

* Soit qu'elle soit reconnue comme un service, c'est-à-dire que la valeur de l'élément `gmd:url` contienne `'request=getcapabilities'`. Dans ce cas, l'objet `dcat:Distribution` aura une propriété `dcat:accessService` dont l'objet `dcat:DataService` portera l'essentiel des informations sur le service.
* Soit qu'un élément `gmd:function` soit présent, avec l'une des valeurs `'download'`, `'offlineAccess'` ou `'order'`.

Exemple avec la première forme, pour un service WMS :

```xml
<gmd:MD_Metadata xmlns:gmd="http://www.isotc211.org/2005/gmd" xmlns:gco="http://www.isotc211.org/2005/gco">
  ...
  <gmd:distributionInfo>
    <gmd:MD_Distribution>
      ...
      <gmd:transferOptions>
        <gmd:MD_DigitalTransferOptions>
          <gmd:onLine>
            <gmd:CI_OnlineResource>
              <gmd:linkage>
                <gmd:URL>https://ogc.geo-ide.developpement-durable.gouv.fr/wxs?map=/opt/data/carto/geoide-catalogue/1.4/org_4942761/23811dae-62cc-439c-bcf2-9159fe92cba2.internet.map&amp;service=WMS&amp;request=GetCapabilities</gmd:URL>
              </gmd:linkage>
              ...
              <gmd:name>
                <gco:CharacterString>Service WMS sur internet</gco:CharacterString>
              </gmd:name>
              ...
            </gmd:CI_OnlineResource>
          </gmd:onLine>
          ...
        </gmd:MD_DigitalTransferOptions>
      </gmd:transferOptions>
      ...
    </gmd:MD_Distribution>
  </gmd:distributionInfo>
  ...
</gmd:MD_Metadata>
```

Exemple avec la seconde forme, pour un service de téléchargement ATOM :

```xml
<gmd:MD_Metadata xmlns:gmd="http://www.isotc211.org/2005/gmd" xmlns:gco="http://www.isotc211.org/2005/gco">
  ...
  <gmd:distributionInfo>
    <gmd:MD_Distribution>
      ...
      <gmd:transferOptions>
        <gmd:MD_DigitalTransferOptions>
          <gmd:onLine>
            <gmd:CI_OnlineResource>
              <gmd:linkage>
                <gmd:URL>https://atom.geo-ide.developpement-durable.gouv.fr/atomArchive/GetResource?id=90dd3756-8b73-4dbc-a99f-01503b507228&amp;dataType=dataset</gmd:URL>
              </gmd:linkage>
              ...
              <gmd:name>
                <gco:CharacterString>Téléchargement simple (Atom) du jeu et des documents associés via internet</gco:CharacterString>
              </gmd:name>
              ...
              <gmd:function>
                <gmd:CI_OnLineFunctionCode codeList="http://standards.iso.org/iso/19139/resources/gmxCodelists.xml#CI_OnLineFunctionCode" codeListValue="download"/>
              </gmd:function>
            </gmd:CI_OnlineResource>
          </gmd:onLine>
          ...
        </gmd:MD_DigitalTransferOptions>
      </gmd:transferOptions>
      ...
    </gmd:MD_Distribution>
  </gmd:distributionInfo>
  ...
</gmd:MD_Metadata>
```

### Références

Les préconisations ci-avant sont déduites des critères utilisés par la transformation GeoDCAT-AP v2.0 pour reconnaître les distributions des données, qui sont plus restrictifs que les standards.

L'usage de `gmd:function` est néanmoins recommandé par le [guide technique INSPIRE](https://github.com/INSPIRE-MIF/technical-guidelines/blob/main/metadata/metadata-iso19139/metadata-iso19139.adoc#3131-resource-locator-for-data-set-or-series) :

> **TG Recommendation 1.9: metadata/2.0/rec/datasets-and-series/resource-locator-additional-info**
>
> The `gmd:name`, `gmd:description`, and `gmd:function/gmd:CI_OnLineFunctionCode` child elements of `gmd:CI_OnlineResource` element containing the given `gmd:linkage` element should also be provided, if possible, to give additional information about the provided URL link. The `gmd:name` and the `gmd:description` elements should contain Non-empty Free Text Elements.
>
> If provided, the `gmd:CI_OnLineFunctionCode` element should point to one of the values of the ISO 19139 code list `CI_OnLineFunctionCode`.


## Séparer la licence des conditions d'accès

### Préconisations

Les éléments de métadonnées INSPIRE correspondant aux "limitations d'accès" d'une part et aux "conditions applicables à l’accès et à l’utilisation" d'autre part devraient être représentés par deux éléments `gmd:resourceConstraints/gmd:MD_LegalConstraints` distincts.

L'élément `gmd:resourceConstraints/gmd:MD_LegalConstraints` qui représente les limitations d'accès INSPIRE contient :

* Un élément `gmd:accessConstraints`.
* Au moins un élément `gmd:otherConstraints` qui définit la limitation d'accès en utilisant le vocabulaire [Limitations on public access](http://inspire.ec.europa.eu/metadata-codelist/LimitationsOnPublicAccess) du registre INSPIRE.

Exemple d'un jeu de données sans restriction d'accès :

```xml
<gmd:MD_Metadata xmlns:gmd="http://www.isotc211.org/2005/gmd" xmlns:gco="http://www.isotc211.org/2005/gco" xmlns:gmx="http://www.isotc211.org/2005/gmx" xmlns:xlink="http://www.w3.org/1999/xlink">
  ...
  <gmd:identificationInfo>
    <gmd:MD_DataIdentification>
      ...
      <gmd:resourceConstraints>
        <gmd:MD_LegalConstraints>
          <gmd:accessConstraints>
            <gmd:MD_RestrictionCode codeListValue="otherRestrictions" codeList="http://standards.iso.org/iso/19139/resources/gmxCodelists.xml#MD_RestrictionCode">otherRestrictions</gmd:MD_RestrictionCode>
          </gmd:accessConstraints>
          <gmd:otherConstraints>
            <gmx:Anchor xlink:href="http://inspire.ec.europa.eu/metadata-codelist/LimitationsOnPublicAccess/noLimitations">Pas de restriction d'accès public selon INSPIRE</gmx:Anchor>
          </gmd:otherConstraints>
          <gmd:otherConstraints>
            <gco:CharacterString>Aucun des articles de la loi ne peut être invoqué pour justifier d'une restriction d'accès public.</gco:CharacterString>
          </gmd:otherConstraints>
        </gmd:MD_LegalConstraints>
      </gmd:resourceConstraints>
      ...
    </gmd:MD_DataIdentification>
  </gmd:identificationInfo>
  ...
</gmd:MD_Metadata>
```

L'élément `gmd:resourceConstraints/gmd:MD_LegalConstraints` correspondant aux "conditions applicables à l’accès et à l’utilisation" contient :

* Soit un élément `gmd:accessConstraints` (si la métadonnée décrit les modalités d'accès à la donnée), soit un élément `gmd:useConstraints` (obligatoirement si la métadonnée spécifie une licence).
* Au moins un élément `gmd:otherConstraints` qui explicite les conditions applicables.

Exemple de représentation d'une licence :

```xml
<gmd:MD_Metadata xmlns:gmd="http://www.isotc211.org/2005/gmd" xmlns:gco="http://www.isotc211.org/2005/gco" xmlns:gmx="http://www.isotc211.org/2005/gmx" xmlns:xlink="http://www.w3.org/1999/xlink">
  ...
  <gmd:identificationInfo>
    <gmd:MD_DataIdentification>
      ...
      <gmd:resourceConstraints>
        <gmd:MD_LegalConstraints>
          <gmd:useConstraints>
            <gmd:MD_RestrictionCode codeListValue="otherRestrictions" codeList="http://standards.iso.org/iso/19139/resources/gmxCodelists.xml#MD_RestrictionCode">otherRestrictions</gmd:MD_RestrictionCode>
          </gmd:useConstraints>
          <gmd:otherConstraints>
            <gmx:Anchor xlink:href="https://www.etalab.gouv.fr/licence-ouverte-open-licence">Licence Ouverte / Open Licence Version 2.0</gmx:Anchor>
          </gmd:otherConstraints>
        </gmd:MD_LegalConstraints>
      </gmd:resourceConstraints>
      ...
    </gmd:MD_DataIdentification>
  </gmd:identificationInfo>
  ...
</gmd:MD_Metadata>
```

Un même élément `gmd:resourceConstraints/gmd:MD_LegalConstraints` ne doit jamais contenir à la fois un élément `gmd:accessConstraints` et un élément `gmd:useConstraints`.

Associer plusieurs éléments `gmd:otherConstraints`, comme dans le premier exemple ci-dessus, ne pose pas de difficulté.

_Voir aussi_ [_Faciliter la reconnaissance des licences_](faciliter-la-reconnaissance-des-licences.md) _et_ [_Le cas des restrictions d'usage_](discussions/le-cas-des-restrictions-dusage.md)_._

### Références

La représentation des [limitations d'accès](https://github.com/INSPIRE-MIF/technical-guidelines/blob/main/metadata/metadata-iso19139/metadata-iso19139.adoc#236-limitations-on-public-access) d'une part et des [conditions applicables à l’accès et à l’utilisation](https://github.com/INSPIRE-MIF/technical-guidelines/blob/main/metadata/metadata-iso19139/metadata-iso19139.adoc#237-conditions-applying-to-access-and-use) d'autre part est très précisément spécifiée par le guide technique INSPIRE, qui insiste notamment sur le fait que ces deux métadonnées doivent être portées par des éléments `gmd:resourceConstraints/gmd:MD_LegalConstraints` séparés. Les préconisations susmentionnées correspondent à une version simplifiée, et donc moins contraignante, des règles de ce guide.

> **TG Requirement C.17: metadata/2.0/req/common/limitations-on-public-access**
>
> Limitations on public access (or lack of such limitations) for the described resource shall be described using exactly one `gmd:resourceConstraints/gmd:MD_LegalConstraints` element. This element shall not be the same one as used for describing conditions applying to access and use.
>
> The limitations on public access (or lack of such limitations) based on reasons referred to in point (a) or in points (c) to (h) of Article 13(1) of INSPIRE Directive quoted above, the `gmd:resourceConstraints/gmd:MD_LegalConstraints` element shall include a combination of
>
> * one instance of `gmd:accessConstraints/gmd:MD_RestrictionCode` element with code list value "otherRestrictions" and
> * at least one instance of `gmd:otherConstraints/gmx:Anchor` pointing to one of the values from the code list for `LimitationsOnPublicAccess`. If there are no limitations on public access, the element shall point to the code list value "noLimitations".

> **TG Requirement C.18: metadata/2.0/req/common/conditions-for-access-and-use**
>
> Conditions for access and use of the described resource shall be described using exactly one `gmd:resourceConstraints/gmd:MD_LegalConstraints element`. This element shall not be the same used for describing limitations on public access.
>
> The `gmd:resourceConstraints/gmd:MD_LegalConstraints` element for conditions for access and use shall be encoded as follows: One instance of either `gmd:accessConstraints` or `gmd:useConstraints` element shall be given. In both cases this element shall contain a `gmd:MD_RestrictionCode` element with code list value "otherRestrictions".
>
> Additionally at least one instance of `gmd:otherConstraints` shall be given describing the actual conditions.
>
> If no conditions apply the `gmd:otherConstraints` shall include a `gmx:Anchor` element pointing to the value "noConditionsApply" in the code list `ConditionsApplyingToAccessAndUse`.
>
> If the conditions are unknown `gmd:otherConstraints` shall include a `gmx:Anchor` element pointing to the value "conditionsUnknown" in the code list `ConditionsApplyingToAccessAndUse`.
>
> In other cases `gmd:otherConstraints` shall include a Non-empty Free Text Element with a textual description of the conditions in the language of the metadata. This text shall include descriptions of terms and conditions, including where applicable, the corresponding fees or an URL pointing to an online resource where these terms and conditions are described.

Le [guide de saisie du CNIG](https://cnig.gouv.fr/IMG/pdf/guide-de-saisie-des-elements-de-metadonnees-inspire-v2.0-1.pdf#%5B%7B%22num%22%3A134%2C%22gen%22%3A0%7D%2C%7B%22name%22%3A%22XYZ%22%7D%2C68%2C785%2C0%5D) consacre une quinzaine de page au sujet, avec de nombreux exemples.


## Faciliter la reconnaissance des licences

### Préconisations

Représenter les licences avec un élément `gmx:Anchor` dont l'attribut `xlink:href` prend pour valeur l'une des URL de licences mentionnées dans la [liste officielle](https://www.data.gouv.fr/fr/pages/legal/licences/) des licences utilisables par les administrations françaises.

Exemple :

```xml
<gmx:Anchor xlink:href="https://spdx.org/licenses/ODbL-1.0">ODC Open Database License (ODbL) version 1.0</gmx:Anchor>
```

### Références

Le [guide technique INSPIRE](https://github.com/INSPIRE-MIF/technical-guidelines/blob/main/metadata/metadata-iso19139/metadata-iso19139.adoc#237-conditions-applying-to-access-and-use) recommande de fournir un lien vers la licence, mais sans expliciter sa formalisation.

> **TG Recommendation C.10: metadata/2.0/rec/common/licences**
>
> For detailed information about the licensing of the resource it is recommended to provide a link to a license type (e.g. http://creativecommons.org/licenses/by/3.0), a website or to a document containing the necessary information.

Pour autant, il [permet](https://github.com/INSPIRE-MIF/technical-guidelines/blob/main/metadata/metadata-iso19139/metadata-iso19139.adoc#212-encoding-of-free-text-values) bien de représenter n'importe quelle valeur textuelle via un élément `gmx:Anchor`, et l'encourage dans le cas où - comme pour les licences - la valeur est définie par une source externe à laquelle il est possible de se référer.

> The ISO 19139 XML Schemas allow using alternative ways of encoding free text. The basic element for providing text of unrestricted length with no internal XML structure is `gco:CharacterString`. This element is appropriate when the text does not refer to a specific external resource or registry, and it is not necessary to highlight the fact that the text is provided using a particular natural language or locale. \[...] When the provided text is a term or code referring to an externally defined explanation or registry value, `gmx:Anchor` element is recommended over `gco:CharacterString`. It contains and additional attribute group enabling linking the provided piece of text with an external describing resource. The most important of these attributes in this context is `xlink:href`, which contains the actual reference in URI format.


## Faciliter la reconnaissance des formats

### Préconisations

Encoder les formats avec des éléments `gmx:Anchor` au lieu de `gco:CharacterString`, en utilisant si possible les URI des [types de média de l'IANA](https://www.iana.org/assignments/media-types/media-types.xml) ou celles du vocabulaire INSPIRE [media-types/application](https://inspire.ec.europa.eu/media-types/application). Ce dernier regroupe les URI IANA des formats de données géographiques les plus courants, et ajoute des URI du registre INSPIRE pour les autres formats de données géographiques fréquemment utilisés mais qui n'ont pas d'URI IANA.

Exemple pour le format Shapefile :

```xml
<gmd:MD_Metadata xmlns:gmd="http://www.isotc211.org/2005/gmd" xmlns:gco="http://www.isotc211.org/2005/gco" xmlns:gmx="http://www.isotc211.org/2005/gmx" xmlns:xlink="http://www.w3.org/1999/xlink">
  ...
  <gmd:distributionInfo>
    <gmd:MD_Distribution>
      <gmd:distributionFormat>
        <gmd:MD_Format>
          <gmd:name>
            <gmx:Anchor xlink:href="http://publications.europa.eu/resource/authority/file-type/SHP">ESRI Shapefile</gmx:Anchor>
          </gmd:name>
          <gmd:version gco:nilReason="unknown"></gmd:version>
        </gmd:MD_Format>
      </gmd:distributionFormat>
      ...
    </gmd:MD_Distribution>
  </gmd:distributionInfo>
  ...
</gmd:MD_Metadata>
```

L'élément `gmd:distributionFormat/gmd:MD_Format` devrait être utilisé pour exprimer le format d'encodage du jeu de données et non celui de l'archive qui l'encapsule.

### Références

Le [guide technique INSPIRE](https://github.com/INSPIRE-MIF/technical-guidelines/blob/main/metadata/metadata-iso19139/metadata-iso19139.adoc#3231-data-encoding) ne dit pas explicitement que les formats de jeu de données doivent être encodés avec des éléments `gmx:Anchor`, mais les explications et l'exemple qu'il donne suggèrent qu'il s'agit d'une bonne pratique et incitent à l'emploi du vocabulaire INSPIRE [media-types/application](https://inspire.ec.europa.eu/media-types/application).

> \[Au sujet de l'exemple 3.18] Data set has been declared to be available both in the INSPIRE Addresses GML Application Schema (encoded in XML) and in Esri Shapefile format. The `gmx:Anchor` is used to describe the latter, as the format is included in the code list for supported INSPIRE media types.