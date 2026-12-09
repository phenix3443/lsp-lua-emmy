<!-- studio-header:start -->
<div align="center">

<a href="https://github.com/panghuli-studio"><img src="https://avatars.githubusercontent.com/u/314172019?v=4" alt="lsp-lua-emmy" width="88" height="88"></a>

# lsp-lua-emmy

**lsp-mode client for EmmyLua-LS-all.jar**

<a href="#overview">Overview</a> · <a href="#quick-start">Install</a> · <a href="#license">License</a> · <a href="https://github.com/phenix3443/lsp-lua-emmy/issues">Issues</a>

<a href="https://github.com/phenix3443/lsp-lua-emmy/blob/master/LICENSE"><img src="https://img.shields.io/github/license/phenix3443/lsp-lua-emmy" alt="License"></a>

</div>
<!-- studio-header:end -->

<a id="overview"></a>

## Overview

lsp-mode client [EmmyLua-LanguageServer](https://github.com/EmmyLua/EmmyLua-LanguageServer), inspired by [lsp-python-ms](https://github.com/andrew-christianson/lsp-python-ms) .

<a id="quick-start"></a>

## Install

Include lsp-lua-emmy in your config in your preferred manner. A minimal use-package initialization might be:

``` emacs-lisp
(use-package lsp-lua-emmy
  :demand
  :ensure nil
  :load-path "~/github/lsp-lua-emmy"
  :hook (lua-mode . lsp)
  :config
  (setq lsp-lua-emmy-jar-path (expand-file-name "EmmyLua-LS-all.jar" user-emacs-directory))
  )
```

<a id="license"></a>

## License

Licensed under [GPL-3.0](LICENSE).

<a id="support"></a>

## Support

<!-- studio-support:start -->
<div align="center">

<a href="https://github.com/sponsors/panghuli-studio"><img src="https://img.shields.io/badge/GitHub-Sponsors-30363d?style=for-the-badge&amp;logo=githubsponsors&amp;logoColor=EA4AAA" alt="GitHub Sponsors" height="28"></a>
<a href="https://paypal.me/phenix3443"><img src="https://img.shields.io/badge/PayPal-00457C?style=for-the-badge&amp;logo=paypal&amp;logoColor=white" alt="PayPal" height="28"></a>
<a href="https://panghuli-studio.github.io/.github/sponsor/?open=wechat"><img src="https://img.shields.io/badge/WeChat-07C160?style=for-the-badge&amp;logo=wechat&amp;logoColor=white" alt="WeChat Pay" height="28"></a>
<a href="https://panghuli-studio.github.io/.github/sponsor/?open=alipay"><img src="https://img.shields.io/badge/Alipay-1677FF?style=for-the-badge&amp;logo=alipay&amp;logoColor=white" alt="Alipay" height="28"></a>

</div>
<!-- studio-support:end -->
