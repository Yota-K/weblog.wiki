## 詳細
ライブラリをアップデート後にデプロイしたら以下のようなエラー発生
```
2:16:49 PM: > next-on-netlify
2:16:49 PM: internal/validators.js:125
2:16:49 PM:     throw new ERR_INVALID_ARG_TYPE(name, 'string', value);
2:16:49 PM:     ^
2:16:49 PM: TypeError [ERR_INVALID_ARG_TYPE]: The "path" argument must be of type string. Received type undefined
2:16:49 PM:     at validateString (internal/validators.js:125:11)
2:16:49 PM:     at join (path.js:1147:7)
2:16:49 PM:     at getNextDistDir (/opt/build/repo/app/node_modules/next-on-netlify/lib/helpers/getNextDistDir.js:8:10)
2:16:49 PM:     at Object.<anonymous> (/opt/build/repo/app/node_modules/next-on-netlify/lib/config.js:21:23)
2:16:49 PM:     at Module._compile (internal/modules/cjs/loader.js:778:30)
2:16:49 PM:     at Object.Module._extensions..js (internal/modules/cjs/loader.js:789:10)
2:16:49 PM:     at Module.load (internal/modules/cjs/loader.js:653:32)
2:16:49 PM:     at tryModuleLoad (internal/modules/cjs/loader.js:593:12)
2:16:49 PM:     at Function.Module._load (internal/modules/cjs/loader.js:585:3)
2:16:49 PM:     at Module.require (internal/modules/cjs/loader.js:692:17)
2:16:49 PM: npm ERR! code ELIFECYCLE
2:16:49 PM: npm ERR! errno 1
2:16:49 PM: npm ERR! karukichi-blog@1.0.0 postbuild: `next-on-netlify`
2:16:49 PM: npm ERR! Exit status 1
2:16:49 PM: npm ERR!
2:16:49 PM: npm ERR! Failed at the karukichi-blog@1.0.0 postbuild script.
2:16:49 PM: npm ERR! This is probably not a problem with npm. There is likely additional logging output above.
2:16:49 PM: npm ERR! A complete log of this run can be found in:
2:16:49 PM: npm ERR!     /opt/buildhome/.npm/_logs/2021-05-09T05_16_49_826Z-debug.log
```

next-on-netlifyのissueを見たら以下のような記述発見

> @marengga could you give this a try with https://github.com/netlify/netlify-plugin-nextjs? this package has been absorbed into that project > and automates a lot of the configuration (which should resolve this)
> 
> thanks!
> https://github.com/netlify/next-on-netlify/issues/3

## 解決策
[netlify-plugin-nextjs](https://github.com/netlify/netlify-plugin-nextjs)という、next-on-netlifyの上位互換版？のプラグインに切り替えたら解決した