---
hide:
  - toc
title: hotio/jackett
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/jackett){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/jackett){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/jackett/jackett){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag16089" onclick="CopyToClipboard('tag16089');return false;" class="tag-decoration">release</div><div id="tag14173" onclick="CopyToClipboard('tag14173');return false;" class="tag-decoration">release-2b33b13</div><div id="tag4682" onclick="CopyToClipboard('tag4682');return false;" class="tag-decoration">release-0.25.204</div><div id="tag28040" onclick="CopyToClipboard('tag28040');return false;" class="tag-decoration">release-v0</div><div id="tag9863" onclick="CopyToClipboard('tag9863');return false;" class="tag-decoration">release-v0.25</div><div id="tag97" onclick="CopyToClipboard('tag97');return false;" class="tag-decoration">release-v0.25.204</div></td><td>Releases</td><td><a href="https://github.com/hotio/jackett/commit/2b33b13458c36ef2a21614cc6f425e47d32db858" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/50035729840" target="_blank">2026-12-17 10:51:18</a></td></tr>
<tr><td><div id="tag24630" onclick="CopyToClipboard('tag24630');return false;" class="tag-decoration">testing</div><div id="tag10418" onclick="CopyToClipboard('tag10418');return false;" class="tag-decoration">testing-d1dcc56</div><div id="tag28486" onclick="CopyToClipboard('tag28486');return false;" class="tag-decoration">testing-0.25.204</div><div id="tag28445" onclick="CopyToClipboard('tag28445');return false;" class="tag-decoration">testing-v0</div><div id="tag24593" onclick="CopyToClipboard('tag24593');return false;" class="tag-decoration">testing-v0.25</div><div id="tag8660" onclick="CopyToClipboard('tag8660');return false;" class="tag-decoration">testing-v0.25.204</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/jackett/commit/d1dcc56c161cd938b9d3600b380a06c588ae25db" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/50035777107" target="_blank">2026-12-17 10:51:35</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="jackett" \
        -p 9117:9117 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="9117/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        ghcr.io/hotio/jackett
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      jackett:
        container_name: jackett
        image: ghcr.io/hotio/jackett
        ports:
          - "9117:9117"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=9117/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
