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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag8387" onclick="CopyToClipboard('tag8387');return false;" class="tag-decoration">release</div><div id="tag23723" onclick="CopyToClipboard('tag23723');return false;" class="tag-decoration">release-d8a2f39</div><div id="tag32449" onclick="CopyToClipboard('tag32449');return false;" class="tag-decoration">release-2.19.2</div><div id="tag11922" onclick="CopyToClipboard('tag11922');return false;" class="tag-decoration">release-v2</div><div id="tag8376" onclick="CopyToClipboard('tag8376');return false;" class="tag-decoration">release-v2.19</div><div id="tag4439" onclick="CopyToClipboard('tag4439');return false;" class="tag-decoration">release-v2.19.2</div></td><td>Releases</td><td><a href="https://github.com/hotio/tautulli/commit/d8a2f397059ec18ee722468d2c5504eb74e6cb1e" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/tautulli/actions/runs/49881202680" target="_blank">2026-12-16 19:11:16</a></td></tr>
<tr><td><div id="tag12600" onclick="CopyToClipboard('tag12600');return false;" class="tag-decoration">testing</div><div id="tag20084" onclick="CopyToClipboard('tag20084');return false;" class="tag-decoration">testing-04effa4</div><div id="tag28533" onclick="CopyToClipboard('tag28533');return false;" class="tag-decoration">testing-2.19.2</div><div id="tag24141" onclick="CopyToClipboard('tag24141');return false;" class="tag-decoration">testing-v2</div><div id="tag4736" onclick="CopyToClipboard('tag4736');return false;" class="tag-decoration">testing-v2.19</div><div id="tag31569" onclick="CopyToClipboard('tag31569');return false;" class="tag-decoration">testing-v2.19.2</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/tautulli/commit/04effa446cd85a2c1c4ed0ab40478c47e88d735a" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/tautulli/actions/runs/49881202624" target="_blank">2026-12-16 19:11:17</a></td></tr>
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
