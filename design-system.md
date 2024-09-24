Welcome to the react-enterprise wiki!
atoms-molecules-organism-template-pages

atoms-->like labels
molecules-->like components Ex Search
organism-->like Header that is combination of atoms and molecules

**Design Systems**
like Carbon, Fluent UI

reset css with normalize-scss

**stylelint**

npm install --save-dev stylelint-prettier prettier
npm install --save-dev stylelint-config-prettier
npm install --save-dev stylelint-config-sass-guidelines

stylelintrc.json
{"rules":{"indentation":2} //this can be removed and add to extend
and this is for rules that we need get error when we have forexample empty block
"plugins"
"extends":["stylelint-config-sass-guidelines",stylelint-config-prettier","styleint-prettier/recommended]
}

and in scripts we should consider which folder we need to have lint
"scripts":{
"lint":"stylelint './**/*.scss'", //forexample this shows that all files stlelint considered
"lint:fix": "yarn lint --fix"  // when we run yarn lint shows error and when we run yarn int:fix it fix error by itself
}

