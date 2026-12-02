TODO:

[ ] - replace _makefile_ with _shellscript_ (b/c then it will all be shell)

[ ] - steps of implementation:

  [ ] - first hack in support for `catimg`
  
  [ ] - then add global/export variable for "Image viewer" or some-such
  
  [ ] - then add toggles into draw code to toggle between w3m-img and `catimg`
  
  [ ] - error when neither `catimg` nor `w3m` are installed
  
  [ ] - auto select `catimg` when `w3m` is not present
  
  [ ] - auto select `catimg` when terminal does not support w3m-img in the first place
