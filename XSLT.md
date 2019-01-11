# XSLTのコツ

* sample

        <?xml version="1.0" encoding="UTF-8"?>
        <xsl:stylesheet
        xmlns:xsl="http://www.w3.org/1999/XSL/Transform"
        version="1.0">

        <xsl:template match="date">
            <span class="date"><xsl:value-of select="."/></span>
        </xsl:template>

        <xsl:template match="*">
            <xsl:element name="{name()}"> <!-- マッチしたのと同じ名前のノードを作って -->
            <xsl:apply-templates select="node()|@*"/> <!-- ノード or 属性のテンプレートを呼ぶ -->
            </xsl:element>
        </xsl:template>

        <xsl:template match="@*|comment()"> <!-- 属性とコメントはそのままコピー -->
            <xsl:copy-of select="."/>
        </xsl:template>
        </xsl:stylesheet>

* 複数`xsl:template`で構成する。