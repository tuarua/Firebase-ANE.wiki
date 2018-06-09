> The contents of this page are based on the original [Firebase Documentation](https://firebase.google.com/docs/dynamic-links/ios/receive)

````actionscript
dynamicLinks.getDynamicLink(onGetDynamicLink);

private function onGetDynamicLink(dynamicLinkResult:DynamicLinkResult, error:DynamicLinkError):void {
    trace(dynamicLinkResult.url);
}
````