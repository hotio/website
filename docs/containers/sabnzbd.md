---
hide:
  - toc
title: hotio/sabnzbd
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/sabnzbd){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/sabnzbd){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/sabnzbd/sabnzbd){ class="header-links" target="_blank" rel="noopener" }  

<div id="tags-table">
  <table>
    <thead>
      <tr>
        <th>Tags <span class="twemoji" title="Click Tag to Copy"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path d="M11 9h2V7h-2m1 13c-4.41 0-8-3.59-8-8s3.59-8 8-8 8 3.59 8 8-3.59 8-8 8m0-18A10 10 0 0 0 2 12a10 10 0 0 0 10 10 10 10 0 0 0 10-10A10 10 0 0 0 12 2m-1 15h2v-6h-2z"></path></svg></span></th>
        <th>Description</th>
        <th>Commit</th>
        <th>Last Updated</th>
      </tr>
    </thead>
    <tbody id="tags-table-body">
<tr><td><div id="tag10691" onclick="CopyToClipboard('tag10691');return false;" class="tag-decoration">nightly</div><div id="tag1878" onclick="CopyToClipboard('tag1878');return false;" class="tag-decoration">nightly-e2e2157</div><div id="tag8856" onclick="CopyToClipboard('tag8856');return false;" class="tag-decoration">nightly-1138dc9c57e129fcf3515938d772110a560f3289</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/sabnzbd/commit/e2e215787073c9cb99a0789f95c9e348d6fdc62e" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/52133140920" target="_blank">2026-12-27 15:51:42</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag9117" onclick="CopyToClipboard('tag9117');return false;" class="tag-decoration">release</div><div id="tag19983" onclick="CopyToClipboard('tag19983');return false;" class="tag-decoration">release-5b75618</div><div id="tag2051" onclick="CopyToClipboard('tag2051');return false;" class="tag-decoration">release-5.2.0</div><div id="tag1287" onclick="CopyToClipboard('tag1287');return false;" class="tag-decoration">release-v5</div><div id="tag1625" onclick="CopyToClipboard('tag1625');return false;" class="tag-decoration">release-v5.2</div><div id="tag16054" onclick="CopyToClipboard('tag16054');return false;" class="tag-decoration">release-v5.2.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/5b756184bdd42870abfe350954b311977d52e027" target="_blank">Modified: meta.json, packages.txt</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/51898027381" target="_blank">2026-12-26 04:40:19</a></td></tr>
<tr><td><div id="tag6226" onclick="CopyToClipboard('tag6226');return false;" class="tag-decoration">testing</div><div id="tag28346" onclick="CopyToClipboard('tag28346');return false;" class="tag-decoration">testing-342fa0b</div><div id="tag28138" onclick="CopyToClipboard('tag28138');return false;" class="tag-decoration">testing-5.2.1RC2</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/342fa0b3605db8db31e3951844d88d1b07c68de2" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/52036240314" target="_blank">2026-12-27 01:10:57</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="sabnzbd" \
        -p 8080:8080 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e WEBUI_PORTS="8080/tcp" \ #(3)!
        -e ARGS="" \
        -e TZ="Etc/UTC" \
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/sabnzbd
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      sabnzbd:
        container_name: sabnzbd
        image: ghcr.io/hotio/sabnzbd
        ports:
          - "8080:8080"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=8080/tcp #(3)!
          - ARGS
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_data>:/data
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
