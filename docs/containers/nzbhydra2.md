---
hide:
  - toc
title: hotio/nzbhydra2
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/nzbhydra2){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/nzbhydra2){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/theotherp/nzbhydra2){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag21129" onclick="CopyToClipboard('tag21129');return false;" class="tag-decoration">release</div><div id="tag14312" onclick="CopyToClipboard('tag14312');return false;" class="tag-decoration">release-396c619</div><div id="tag17221" onclick="CopyToClipboard('tag17221');return false;" class="tag-decoration">release-9.4.0</div><div id="tag8498" onclick="CopyToClipboard('tag8498');return false;" class="tag-decoration">release-v9</div><div id="tag17604" onclick="CopyToClipboard('tag17604');return false;" class="tag-decoration">release-v9.4</div><div id="tag29978" onclick="CopyToClipboard('tag29978');return false;" class="tag-decoration">release-v9.4.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/nzbhydra2/commit/396c619ae8860ea1991c8fa6c8637c6e337e7f98" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/nzbhydra2/actions/runs/48243603559" target="_blank">2026-12-09 06:25:13</a></td></tr>
<tr><td><div id="tag26695" onclick="CopyToClipboard('tag26695');return false;" class="tag-decoration">testing</div><div id="tag32568" onclick="CopyToClipboard('tag32568');return false;" class="tag-decoration">testing-29d993b</div><div id="tag17818" onclick="CopyToClipboard('tag17818');return false;" class="tag-decoration">testing-9.4.0</div><div id="tag20812" onclick="CopyToClipboard('tag20812');return false;" class="tag-decoration">testing-v9</div><div id="tag5317" onclick="CopyToClipboard('tag5317');return false;" class="tag-decoration">testing-v9.4</div><div id="tag25555" onclick="CopyToClipboard('tag25555');return false;" class="tag-decoration">testing-v9.4.0</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/nzbhydra2/commit/29d993b2a257874830f52069393df1f2bae2b46a" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/nzbhydra2/actions/runs/48033435936" target="_blank">2026-12-08 09:49:57</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="nzbhydra2" \
        -p 5076:5076 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="5076/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        ghcr.io/hotio/nzbhydra2
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      nzbhydra2:
        container_name: nzbhydra2
        image: ghcr.io/hotio/nzbhydra2
        ports:
          - "5076:5076"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=5076/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
