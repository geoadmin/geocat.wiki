--- Setup Checklist ---

### Clone geocat
    git clone git@github.com:camptocamp/geocat.git
    cd geocat

### Checkout development branch
    git checkout geocat_trunk

### Create configuration overrides file
 1. Evaluate web/dev-config/override-config-dev-default.xml
 2. If defaults are not satisfactory then 
  * Copy file and change defaults
  * or
  * Create new Xml File with form:
<!-- -->
    '<overrides>
      <import file="<full-path-to override-config-dev-default.xml>"/>
      ... Overrides defaults
    </overrides>

