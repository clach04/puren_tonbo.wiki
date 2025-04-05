## vimcrypt format

There are a few different formats https://github.com/vim/vim/blob/master/runtime/doc/editing.txt#L1547:

 1. zip - weak method, backwards compatible - ❗ DO NOT USE ❗ Available in Vim 7.2 and earlier
 2. blowfish - method with flaws - ❗ DO NOT USE ❗ Available in Vim 7.3
 3. blowfish2 - medium method with flaws - ❗ DO NOT USE ❗ Available in Vim 7.4.399
 4. xchacha20/xchacha20v2 available in Vim 8.2.3022+ - medium strong method using libsodium - https://github.com/vim/vim/blob/8daae6fea9080a0825b5d6b3bb38960d5064bf1b/runtime/doc/options.txt#L2673 - No support in puren_tonbo

None of these formats are supported by NeoVIM/nvim - https://github.com/neovim/neovim/commit/85338fe1d5a56f82546e16c305c2048c081771e0

## Resources

### Docs

  * puren_tonbo support https://github.com/clach04/puren_tonbo?tab=readme-ov-file#vimcrypt
  * https://vim.fandom.com/wiki/Encryption
  * https://github.com/clach04/puren_tonbo/issues/4
  * https://github.com/clach04/puren_tonbo/issues/27

### Code

* https://github.com/nlitsme/vimdecrypt used by Puren Tonbo (note also covers weakss and cracking).
* password breaker/guesser https://gist.github.com/amtal/d482a2f8913bc6e2c2e0
* https://github.com/gertjanvanzwieten/vimdecrypt blowfish2 ONLY GPL implementation
* https://github.com/nowox/vim-blowfish C code (not working/complete)

## Alternatives

  * https://github.com/MoserMichael/vimcrypt2
  * https://github.com/MoserMichael/vimcrypt

