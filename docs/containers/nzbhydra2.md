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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag8393" onclick="CopyToClipboard('tag8393');return false;" class="tag-decoration">release</div><div id="tag18296" onclick="CopyToClipboard('tag18296');return false;" class="tag-decoration">release-17004a5</div><div id="tag12337" onclick="CopyToClipboard('tag12337');return false;" class="tag-decoration">release-9.4.0</div><div id="tag9743" onclick="CopyToClipboard('tag9743');return false;" class="tag-decoration">release-v9</div><div id="tag32612" onclick="CopyToClipboard('tag32612');return false;" class="tag-decoration">release-v9.4</div><div id="tag28541" onclick="CopyToClipboard('tag28541');return false;" class="tag-decoration">release-v9.4.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/nzbhydra2/commit/17004a560dadbe73729824853351f1f7c1dc2d7c" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/nzbhydra2/actions/runs/46914432253" target="_blank">2026-12-02 15:25:35</a></td></tr>
<tr><td><div id="tag28863" onclick="CopyToClipboard('tag28863');return false;" class="tag-decoration">testing</div><div id="tag7187" onclick="CopyToClipboard('tag7187');return false;" class="tag-decoration">testing-e801cd6</div><div id="tag4253" onclick="CopyToClipboard('tag4253');return false;" class="tag-decoration">testing-9.4.0</div><div id="tag3807" onclick="CopyToClipboard('tag3807');return false;" class="tag-decoration">testing-v9</div><div id="tag16170" onclick="CopyToClipboard('tag16170');return false;" class="tag-decoration">testing-v9.4</div><div id="tag20408" onclick="CopyToClipboard('tag20408');return false;" class="tag-decoration">testing-v9.4.0</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/nzbhydra2/commit/e801cd644886d81c392d964b91da0ff285e58a7a" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/nzbhydra2/actions/runs/46914468490" target="_blank">2026-12-02 15:25:45</a></td></tr>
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
