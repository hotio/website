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
<tr><td><div id="tag21236" onclick="CopyToClipboard('tag21236');return false;" class="tag-decoration">nightly</div><div id="tag20781" onclick="CopyToClipboard('tag20781');return false;" class="tag-decoration">nightly-528d051</div><div id="tag1190" onclick="CopyToClipboard('tag1190');return false;" class="tag-decoration">nightly-0a3f5d5598a099f73025fa6aaf9d54a6be7a25c1</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/sabnzbd/commit/528d0513311461b4cb01609c833488342efa88a2" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/52010794421" target="_blank">2026-12-26 21:24:20</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag32358" onclick="CopyToClipboard('tag32358');return false;" class="tag-decoration">release</div><div id="tag10500" onclick="CopyToClipboard('tag10500');return false;" class="tag-decoration">release-5b75618</div><div id="tag16680" onclick="CopyToClipboard('tag16680');return false;" class="tag-decoration">release-5.2.0</div><div id="tag31915" onclick="CopyToClipboard('tag31915');return false;" class="tag-decoration">release-v5</div><div id="tag17745" onclick="CopyToClipboard('tag17745');return false;" class="tag-decoration">release-v5.2</div><div id="tag22495" onclick="CopyToClipboard('tag22495');return false;" class="tag-decoration">release-v5.2.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/5b756184bdd42870abfe350954b311977d52e027" target="_blank">Modified: meta.json, packages.txt</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/51898027381" target="_blank">2026-12-26 04:40:19</a></td></tr>
<tr><td><div id="tag22876" onclick="CopyToClipboard('tag22876');return false;" class="tag-decoration">testing</div><div id="tag10885" onclick="CopyToClipboard('tag10885');return false;" class="tag-decoration">testing-38e8224</div><div id="tag29082" onclick="CopyToClipboard('tag29082');return false;" class="tag-decoration">testing-5.2.1RC1</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/38e822411175c925513d09016c48fd81becbb1bc" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/51898027389" target="_blank">2026-12-26 04:40:19</a></td></tr>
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
