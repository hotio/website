---
hide:
  - toc
title: hotio/tautulli
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/tautulli){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/tautulli){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/tautulli/tautulli){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag17246" onclick="CopyToClipboard('tag17246');return false;" class="tag-decoration">release</div><div id="tag20839" onclick="CopyToClipboard('tag20839');return false;" class="tag-decoration">release-e7f6695</div><div id="tag25861" onclick="CopyToClipboard('tag25861');return false;" class="tag-decoration">release-2.19.2</div><div id="tag4820" onclick="CopyToClipboard('tag4820');return false;" class="tag-decoration">release-v2</div><div id="tag2719" onclick="CopyToClipboard('tag2719');return false;" class="tag-decoration">release-v2.19</div><div id="tag32197" onclick="CopyToClipboard('tag32197');return false;" class="tag-decoration">release-v2.19.2</div></td><td>Releases</td><td><a href="https://github.com/hotio/tautulli/commit/e7f66957a4f49a1c952148fa3b3e2d93aa705b0c" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/tautulli/actions/runs/52873048598" target="_blank">2026-12-31 00:45:17</a></td></tr>
<tr><td><div id="tag25361" onclick="CopyToClipboard('tag25361');return false;" class="tag-decoration">testing</div><div id="tag2232" onclick="CopyToClipboard('tag2232');return false;" class="tag-decoration">testing-5485d13</div><div id="tag17753" onclick="CopyToClipboard('tag17753');return false;" class="tag-decoration">testing-2.19.2</div><div id="tag1024" onclick="CopyToClipboard('tag1024');return false;" class="tag-decoration">testing-v2</div><div id="tag13542" onclick="CopyToClipboard('tag13542');return false;" class="tag-decoration">testing-v2.19</div><div id="tag9520" onclick="CopyToClipboard('tag9520');return false;" class="tag-decoration">testing-v2.19.2</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/tautulli/commit/5485d139db34fb9701c07565eaff3d9b5d53ec73" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/tautulli/actions/runs/52873048921" target="_blank">2026-12-31 00:45:18</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="tautulli" \
        -p 8181:8181 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="8181/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        ghcr.io/hotio/tautulli
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      tautulli:
        container_name: tautulli
        image: ghcr.io/hotio/tautulli
        ports:
          - "8181:8181"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=8181/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
