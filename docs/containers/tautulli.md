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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag13022" onclick="CopyToClipboard('tag13022');return false;" class="tag-decoration">release</div><div id="tag17882" onclick="CopyToClipboard('tag17882');return false;" class="tag-decoration">release-ce89de4</div><div id="tag16079" onclick="CopyToClipboard('tag16079');return false;" class="tag-decoration">release-2.19.2</div><div id="tag5958" onclick="CopyToClipboard('tag5958');return false;" class="tag-decoration">release-v2</div><div id="tag19060" onclick="CopyToClipboard('tag19060');return false;" class="tag-decoration">release-v2.19</div><div id="tag1047" onclick="CopyToClipboard('tag1047');return false;" class="tag-decoration">release-v2.19.2</div></td><td>Releases</td><td><a href="https://github.com/hotio/tautulli/commit/ce89de4c00baadbc181076c1fe56f0fac8f2a7da" target="_blank">Modified: packages.txt</a></td><td><a href="https://github.com/hotio/tautulli/actions/runs/52022882978" target="_blank">2026-12-26 23:09:59</a></td></tr>
<tr><td><div id="tag27887" onclick="CopyToClipboard('tag27887');return false;" class="tag-decoration">testing</div><div id="tag24999" onclick="CopyToClipboard('tag24999');return false;" class="tag-decoration">testing-7dbc8fb</div><div id="tag1143" onclick="CopyToClipboard('tag1143');return false;" class="tag-decoration">testing-2.19.2</div><div id="tag14552" onclick="CopyToClipboard('tag14552');return false;" class="tag-decoration">testing-v2</div><div id="tag24250" onclick="CopyToClipboard('tag24250');return false;" class="tag-decoration">testing-v2.19</div><div id="tag31533" onclick="CopyToClipboard('tag31533');return false;" class="tag-decoration">testing-v2.19.2</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/tautulli/commit/7dbc8fb04328c8df39dc8a0638e5a2deb8439ec7" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/tautulli/actions/runs/52749022513" target="_blank">2026-12-30 12:22:14</a></td></tr>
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
