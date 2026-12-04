{{ $content := `This feature is available as part of the Observability Suite.
To add the Observability Suite to your project and take advantage of this feature,
[contact Support](/learn/overview/get-support.md).`}}

{{ partial "premium-features/banner" ( dict "context" . "content" $content "title" "Observability Suite" )}}
