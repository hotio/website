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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag12667" onclick="CopyToClipboard('tag12667');return false;" class="tag-decoration">release</div><div id="tag10878" onclick="CopyToClipboard('tag10878');return false;" class="tag-decoration">release-f5cfa03</div><div id="tag28119" onclick="CopyToClipboard('tag28119');return false;" class="tag-decoration">release-9.4.0</div><div id="tag5586" onclick="CopyToClipboard('tag5586');return false;" class="tag-decoration">release-v9</div><div id="tag13563" onclick="CopyToClipboard('tag13563');return false;" class="tag-decoration">release-v9.4</div><div id="tag12793" onclick="CopyToClipboard('tag12793');return false;" class="tag-decoration">release-v9.4.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/nzbhydra2/commit/f5cfa03a01a9a786ebe8922a471e3f0283552c30" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/nzbhydra2/actions/runs/47166764494" target="_blank">2026-12-03 17:49:17</a></td></tr>
<tr><td><div id="tag24488" onclick="CopyToClipboard('tag24488');return false;" class="tag-decoration">testing</div><div id="tag16554" onclick="CopyToClipboard('tag16554');return false;" class="tag-decoration">testing-3812a46</div><div id="tag25981" onclick="CopyToClipboard('tag25981');return false;" class="tag-decoration">testing-9.4.0</div><div id="tag19762" onclick="CopyToClipboard('tag19762');return false;" class="tag-decoration">testing-v9</div><div id="tag30422" onclick="CopyToClipboard('tag30422');return false;" class="tag-decoration">testing-v9.4</div><div id="tag13912" onclick="CopyToClipboard('tag13912');return false;" class="tag-decoration">testing-v9.4.0</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/nzbhydra2/commit/3812a465368f45c6f5339347ed376dbe3915ed44" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/nzbhydra2/actions/runs/47685780816" target="_blank">2026-12-06 18:31:16</a></td></tr>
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
