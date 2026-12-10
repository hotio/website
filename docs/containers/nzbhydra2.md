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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag10272" onclick="CopyToClipboard('tag10272');return false;" class="tag-decoration">release</div><div id="tag11089" onclick="CopyToClipboard('tag11089');return false;" class="tag-decoration">release-5753c90</div><div id="tag10043" onclick="CopyToClipboard('tag10043');return false;" class="tag-decoration">release-9.4.0</div><div id="tag32047" onclick="CopyToClipboard('tag32047');return false;" class="tag-decoration">release-v9</div><div id="tag29305" onclick="CopyToClipboard('tag29305');return false;" class="tag-decoration">release-v9.4</div><div id="tag27023" onclick="CopyToClipboard('tag27023');return false;" class="tag-decoration">release-v9.4.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/nzbhydra2/commit/5753c902eccb193208714c247bde362a78b2953a" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/nzbhydra2/actions/runs/48531390714" target="_blank">2026-12-10 11:03:09</a></td></tr>
<tr><td><div id="tag1622" onclick="CopyToClipboard('tag1622');return false;" class="tag-decoration">testing</div><div id="tag15228" onclick="CopyToClipboard('tag15228');return false;" class="tag-decoration">testing-545d31b</div><div id="tag25165" onclick="CopyToClipboard('tag25165');return false;" class="tag-decoration">testing-9.4.0</div><div id="tag2340" onclick="CopyToClipboard('tag2340');return false;" class="tag-decoration">testing-v9</div><div id="tag4462" onclick="CopyToClipboard('tag4462');return false;" class="tag-decoration">testing-v9.4</div><div id="tag13490" onclick="CopyToClipboard('tag13490');return false;" class="tag-decoration">testing-v9.4.0</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/nzbhydra2/commit/545d31b8b950388f3f8f82a7e74cb92674c8f10e" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/nzbhydra2/actions/runs/48531392716" target="_blank">2026-12-10 11:03:10</a></td></tr>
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
