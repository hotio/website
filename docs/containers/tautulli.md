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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag8480" onclick="CopyToClipboard('tag8480');return false;" class="tag-decoration">release</div><div id="tag78" onclick="CopyToClipboard('tag78');return false;" class="tag-decoration">release-08451b4</div><div id="tag16317" onclick="CopyToClipboard('tag16317');return false;" class="tag-decoration">release-2.19.2</div><div id="tag10823" onclick="CopyToClipboard('tag10823');return false;" class="tag-decoration">release-v2</div><div id="tag18141" onclick="CopyToClipboard('tag18141');return false;" class="tag-decoration">release-v2.19</div><div id="tag9100" onclick="CopyToClipboard('tag9100');return false;" class="tag-decoration">release-v2.19.2</div></td><td>Releases</td><td><a href="https://github.com/hotio/tautulli/commit/08451b41cc8fe56dd0c9b443de41cf6e2d43416d" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/tautulli/actions/runs/48850643397" target="_blank">2026-12-11 18:44:35</a></td></tr>
<tr><td><div id="tag30214" onclick="CopyToClipboard('tag30214');return false;" class="tag-decoration">testing</div><div id="tag26323" onclick="CopyToClipboard('tag26323');return false;" class="tag-decoration">testing-b69579e</div><div id="tag3946" onclick="CopyToClipboard('tag3946');return false;" class="tag-decoration">testing-2.19.2</div><div id="tag28839" onclick="CopyToClipboard('tag28839');return false;" class="tag-decoration">testing-v2</div><div id="tag2845" onclick="CopyToClipboard('tag2845');return false;" class="tag-decoration">testing-v2.19</div><div id="tag27464" onclick="CopyToClipboard('tag27464');return false;" class="tag-decoration">testing-v2.19.2</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/tautulli/commit/b69579e33ec1eeb8cb7bbbba5a823001d0c73192" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/tautulli/actions/runs/48386665799" target="_blank">2026-12-09 19:30:15</a></td></tr>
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
