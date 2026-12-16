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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag15225" onclick="CopyToClipboard('tag15225');return false;" class="tag-decoration">release</div><div id="tag30316" onclick="CopyToClipboard('tag30316');return false;" class="tag-decoration">release-86cc50a</div><div id="tag7444" onclick="CopyToClipboard('tag7444');return false;" class="tag-decoration">release-2.19.2</div><div id="tag3651" onclick="CopyToClipboard('tag3651');return false;" class="tag-decoration">release-v2</div><div id="tag20078" onclick="CopyToClipboard('tag20078');return false;" class="tag-decoration">release-v2.19</div><div id="tag17031" onclick="CopyToClipboard('tag17031');return false;" class="tag-decoration">release-v2.19.2</div></td><td>Releases</td><td><a href="https://github.com/hotio/tautulli/commit/86cc50aedbaa0f719c313408c226e7e743307f0d" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/tautulli/actions/runs/49424796997" target="_blank">2026-12-14 23:59:42</a></td></tr>
<tr><td><div id="tag10277" onclick="CopyToClipboard('tag10277');return false;" class="tag-decoration">testing</div><div id="tag27035" onclick="CopyToClipboard('tag27035');return false;" class="tag-decoration">testing-04effa4</div><div id="tag11796" onclick="CopyToClipboard('tag11796');return false;" class="tag-decoration">testing-2.19.2</div><div id="tag27672" onclick="CopyToClipboard('tag27672');return false;" class="tag-decoration">testing-v2</div><div id="tag17382" onclick="CopyToClipboard('tag17382');return false;" class="tag-decoration">testing-v2.19</div><div id="tag13031" onclick="CopyToClipboard('tag13031');return false;" class="tag-decoration">testing-v2.19.2</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/tautulli/commit/04effa446cd85a2c1c4ed0ab40478c47e88d735a" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/tautulli/actions/runs/49881202624" target="_blank">2026-12-16 19:11:17</a></td></tr>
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
