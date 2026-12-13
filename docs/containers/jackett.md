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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag7536" onclick="CopyToClipboard('tag7536');return false;" class="tag-decoration">release</div><div id="tag26121" onclick="CopyToClipboard('tag26121');return false;" class="tag-decoration">release-5355174</div><div id="tag4002" onclick="CopyToClipboard('tag4002');return false;" class="tag-decoration">release-0.25.153</div><div id="tag7477" onclick="CopyToClipboard('tag7477');return false;" class="tag-decoration">release-v0</div><div id="tag5687" onclick="CopyToClipboard('tag5687');return false;" class="tag-decoration">release-v0.25</div><div id="tag29226" onclick="CopyToClipboard('tag29226');return false;" class="tag-decoration">release-v0.25.153</div></td><td>Releases</td><td><a href="https://github.com/hotio/jackett/commit/53551742f859cd34d835de1ee51ae20289d6931a" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/49086356416" target="_blank">2026-12-13 08:18:39</a></td></tr>
<tr><td><div id="tag7015" onclick="CopyToClipboard('tag7015');return false;" class="tag-decoration">testing</div><div id="tag8692" onclick="CopyToClipboard('tag8692');return false;" class="tag-decoration">testing-14dd390</div><div id="tag9317" onclick="CopyToClipboard('tag9317');return false;" class="tag-decoration">testing-0.25.143</div><div id="tag30966" onclick="CopyToClipboard('tag30966');return false;" class="tag-decoration">testing-v0</div><div id="tag11074" onclick="CopyToClipboard('tag11074');return false;" class="tag-decoration">testing-v0.25</div><div id="tag7387" onclick="CopyToClipboard('tag7387');return false;" class="tag-decoration">testing-v0.25.143</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/jackett/commit/14dd3904036dad2cba5be136a40b31ad83e81d6e" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/49014207849" target="_blank">2026-12-12 19:07:57</a></td></tr>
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
