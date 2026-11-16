## Python file header (Deprecated)
As User snippets:

```
{
	"HEADER":{
		"prefix": "header",
		"body": [
		"#!/usr/bin/env python",
		"# -*-coding:utf-8 -*-", 
		"#******************************************************************************",
		"#    $TM_FILENAME",
		"# <BRIEF DESCRIPTION>",
		"#",
		"# $CURRENT_YEAR/$CURRENT_MONTH/$CURRENT_DATE $CURRENT_HOUR:$CURRENT_MINUTE:$CURRENT_SECOND - <AUTHOR>",
		"#******************************************************************************",
		"$0"
	],
	}
}
```
## Más completo user snippet

Crear User Snippet con nombre "fileheaders"

```
{
    "Closed code fileheader": {
        "prefix": "header-eula",
        "description": "Inserta encabezado de software propietario",
        "body": [
            "$LINE_COMMENT $WORKSPACE_NAME - ${1:_Breve_descripción_del_programa_}",
            "$LINE_COMMENT Copyright (c) $CURRENT_YEAR ${2:Ing. SJTosco}. Todos los derechos reservados.",
            "$LINE_COMMENT Software propietario y confidencial. Prohibida su copia, modificación o distribución.",
            "$0"
        ]
    },
    "GPLv3 Full FSF Header": {
        "prefix": "header-gplv3-full",
        "description": "Encabezado completo estándar recomendado por la FSF para GPLv3",
        "body": [
            "$LINE_COMMENT $WORKSPACE_NAME - ${1:_Breve_descripción_del_programa_}",
            "$LINE_COMMENT Copyright (C) $CURRENT_YEAR ${2:Ing. SJTosco}",
            "$LINE_COMMENT",
            "$LINE_COMMENT This program is free software: you can redistribute it and/or modify",
            "$LINE_COMMENT it under the terms of the GNU General Public License as published by",
            "$LINE_COMMENT the Free Software Foundation, either version 3 of the License, or",
            "$LINE_COMMENT (at your option) any later version.",
            "$LINE_COMMENT",
            "$LINE_COMMENT This program is distributed in the hope that it will be useful,",
            "$LINE_COMMENT but WITHOUT ANY WARRANTY; without even the implied warranty of",
            "$LINE_COMMENT MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the",
            "$LINE_COMMENT GNU General Public License for more details.",
            "$LINE_COMMENT",
            "$LINE_COMMENT You should have received a copy of the GNU General Public License",
            "$LINE_COMMENT along with this program.  If not, see <https://www.gnu.org/licenses/>.",
            "$0"
        ]
    }
}
```

## Config para autodockstring

Agregar en user settings.json:

```
    "autoDocstring.docstringFormat": "google",
    "autoDocstring.quoteStyle": "\"\"\"",
    "autoDocstring.generateDocstringOnEnter": true,
    "autoDocstring.guessTypes": true,
    "autoDocstring.includeName": false,
    "autoDocstring.includeExtendedSummary": false
```
